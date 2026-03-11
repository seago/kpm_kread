# kpm_kread

A **KernelPatch Module (KPM)** that exposes a secure ioctl interface for reading and writing the physical memory of any process on ARM64 Android kernels.

> **Note:** This is an initial reference implementation. It demonstrates the core physical-memory read/write technique and is not intended to be a drop-in, production-ready solution.

---

## Table of Contents

1. [Overview](#overview)
2. [Architecture](#architecture)
3. [Source-Code Analysis](#source-code-analysis)
   - [Module Metadata](#module-metadata)
   - [Helper Utilities](#helper-utilities)
   - [Data Structures](#data-structures)
   - [Page-Table Walker (`pgtable_to_tkpa`)](#page-table-walker-pgtable_to_tkpa)
   - [Page-Table Initialisation (`pgtable_init`)](#page-table-initialisation-pgtable_init)
   - [Memory Read/Write (`my_mod_rw`)](#memory-readwrite-my_mod_rw)
   - [ioctl Hook (`_before`)](#ioctl-hook-_before)
   - [Control Channel (`syscall_hook_control0`)](#control-channel-syscall_hook_control0)
   - [Module Lifecycle](#module-lifecycle)
4. [Security Design](#security-design)
5. [Known Limitations](#known-limitations)
6. [Build Instructions](#build-instructions)
7. [License](#license)

---

## Overview

KernelPatch is an Android kernel patching framework that loads small kernel modules (`.kpm` files) at runtime without requiring a custom kernel image. This module hooks the `ioctl` syscall and intercepts calls that carry a matching command code and a session key. When a valid request arrives the module:

1. Resolves the target process's page-global-directory (PGD) pointer from its `mm_struct`.
2. Walks the ARM64 page tables to translate the requested virtual address to a kernel physical address.
3. Converts that physical address back to a kernel virtual address and copies data to/from the calling process.

---

## Architecture

```
User space                        Kernel space (KPM)
──────────────────────────────────────────────────────────
app calls                         _before() hook intercepts
  ioctl(fd, ioctl_cmd, &req)  ──► validates key
                                  calls my_mod_rw()
                                    └─ find_task_by_vpid()
                                    └─ get_task_mm()
                                    └─ pgtable_to_tkpa()   walk page tables
                                    └─ phys_to_virt_()     PA → KVA
                                    └─ __arch_copy_to/from_user()
```

---

## Source-Code Analysis

### Module Metadata

```c
KPM_NAME("kpm_kread");
KPM_VERSION("1.0.0");
KPM_LICENSE("GPL v2");
KPM_AUTHOR("溺");
KPM_DESCRIPTION("https://github.com/niqiuqiux/kpm_kread");
```

Standard KPM registration macros that embed the module name, version, license, author and description into the compiled `.kpm` binary.

---

### Helper Utilities

| Function | Purpose |
|---|---|
| `hex_to_u64(str)` | Parses a `"0x…"` or plain hex string into a `uint64_t`. Used when passing addresses as ASCII strings. |
| `find_char_position(str, ch)` | Returns the index of the first occurrence of `ch` in `str`, or `-1`. |
| `str_to_positive_int(str)` | Converts a decimal ASCII string to a non-negative `int`, stopping at the first non-digit. |
| `kbasename(path)` | Returns the final component of a path (similar to POSIX `basename`), delegating to the kernel's `strrchr`. |

The three kernel-function lookup macros abstract the KPM symbol-resolution API:

```c
kfunc_match(func)   // resolve + fail-fast if not found
kfunc_call(func, …) // call only if resolved
k_rt_call(func, …)  // call, always returning result
k_call(func, …)     // call (no implicit return)
```

---

### Data Structures

```c
struct kpm_read {
    uint64_t key;    // session authentication key
    int      pid;    // target process PID (virtual/namespace PID)
    int      size;   // number of bytes to transfer
    uint64_t addr;   // target virtual address in the process
    void    *buffer; // user-space buffer for the data
};
```

This struct is copied from user space on every ioctl call. The `key` field is compared against a kernel-side secret generated at module load time, providing a simple anti-bypass mechanism.

---

### Page-Table Walker (`pgtable_to_tkpa`)

```c
uint64_t pgtable_to_tkpa(uint64_t pgd, uint64_t va);
```

This is the core of the module. It performs a software ARM64 page-table walk entirely in kernel space:

1. **Level loop** — iterates from the first active page-table level (`4 - page_level_`) up to level 3, computing the correct index into each table using the architecture-mandated shifts derived from `page_shift_` and the virtual address.
2. **Descriptor decode** — for each entry:
   - `0b11` → *table descriptor*: the next-level table PA is extracted from bits `[47:page_shift_]`.
   - `0b01` → *block descriptor*: the block PA is extracted and the loop exits early, recording the level at which the block was found (`block_lv`).
   - anything else → *invalid*: returns `0`.
3. **Final PA** — combines the aligned block/page PA with the in-page (or in-block) offset of `va`, honouring the variable block size for levels 1 and 2.

The function supports all three ARM64 granule sizes (4 KB, 16 KB, 64 KB) because `page_shift_` is read dynamically from `TCR_EL1.TG1`.

---

### Page-Table Initialisation (`pgtable_init`)

```c
int pgtable_init(void);
```

Called once at module load. Reads ARM64 system registers to populate the module-global layout variables:

| Variable | Source | Meaning |
|---|---|---|
| `CONFIG_ARM64_VA_BITS` | `TCR_EL1` bits[21:16] | Kernel virtual-address space width |
| `page_shift_` | `TCR_EL1` bits[31:30] (`TG1`) | log₂ of the page size (12/14/16) |
| `page_level_` | derived | Number of page-table levels |
| `page_offset` | derived (kernel-version aware) | Start of the kernel linear map |
| `phys_offset` | `memstart_addr` kernel variable | Physical memory base address |
| `PAGE_SIZE` / `PAGE_SIZE_MASK` | derived | Page size and alignment mask |

Address-translation helpers:

```c
phys_to_virt_(pa)  →  ((pa - phys_offset) | page_offset)
virt_to_phys_(va)  →  ((va - page_offset) + phys_offset)   // kernel ≥ 5.x
                       ((va & ~page_offset) + phys_offset)  // kernel 4.x
```

---

### Memory Read/Write (`my_mod_rw`)

```c
int my_mod_rw(int pid, uint64_t va, size_t len, void *__user out, int rw);
```

Steps:

1. `find_task_by_vpid(pid)` — looks up the task by its VPid (namespace-local PID).
2. `get_task_mm(task)` — obtains the `mm_struct` (increments refcount).
3. Reads the process PGD pointer from the mm at the architecture-specific `pgd_offset` (supplied by the KPM framework's `mm_struct_offset`).
4. Calls `pgtable_to_tkpa` to obtain the kernel physical address.
5. Converts to a kernel virtual address with `phys_to_virt_`.
6. Copies data:
   - `rw == 0` → `__arch_copy_to_user(out, kva, chunk_size)` (process → user buffer)
   - `rw == 1` → `__arch_copy_from_user(kva, out, chunk_size)` (user buffer → process)
7. Calls `mmput` to release the mm reference.

> **Current limitation:** Only the first page chunk (`min(len, PAGE_SIZE - page_offset)`) is transferred. Multi-page reads that cross a page boundary require a loop (see [Known Limitations](#known-limitations)).

---

### ioctl Hook (`_before`)

```c
static long _before(hook_fargs3_t *args, void *udata);
```

Installed via `fp_hook_syscalln(__NR_ioctl, 3, _before, 0, 0)` and invoked before every `ioctl` syscall:

1. Checks `args->arg1` (the `cmd` argument) against the randomised `ioctl_cmd`; unrelated ioctl calls pass through unchanged.
2. Copies the `kpm_read` struct from user space.
3. Validates `req.key` against `key_vertify`.
4. Calls `my_mod_rw` and stores the return code in `args->ret`.
5. Sets `args->skip_origin = true` to suppress the original ioctl handler.

---

### Control Channel (`syscall_hook_control0`)

```c
static long syscall_hook_control0(const char *args, char *__user out_msg, int outlen);
```

Registered with `KPM_CTL0`. Handles out-of-band control messages from user space via KernelPatch's control interface. Currently implements one command:

| Command | Response |
|---|---|
| `"get_key"` | Returns the string `"<key_vertify_hex>-<ioctl_cmd_hex>"` to the caller's buffer |

This allows a privileged user-space client to obtain the session key and ioctl command code after module load.

---

### Module Lifecycle

| Macro | Function | Action |
|---|---|---|
| `KPM_INIT` | `syscall_hook_demo_init` | Generate random key+cmd, init page-table globals, resolve kernel functions, install ioctl hook |
| `KPM_CTL0` | `syscall_hook_control0` | Handle `"get_key"` control messages |
| `KPM_EXIT` | `syscall_hook_demo_exit` | Uninstall the ioctl hook |

---

## Security Design

- **Randomised gating:** Both the ioctl command code (`ioctl_cmd`) and the authentication key (`key_vertify`) are generated with `get_random_u64()` at load time. An attacker who does not have access to the KernelPatch control interface cannot guess either value.
- **Key distribution:** The key is only retrievable through the KPM control channel (`KPM_CTL0`), which is accessible only to root/privileged processes that already have access to the KernelPatch device.
- **No persistent credentials:** The key and command code are regenerated on every module load; they are never stored on disk.

---

## Known Limitations

1. **Single-page transfers only.** `my_mod_rw` transfers at most `PAGE_SIZE - (va & (PAGE_SIZE-1))` bytes in one call. Reading across a page boundary requires the caller to issue multiple ioctl requests or the module to add a loop.
2. **No write path exposed via ioctl.** The `_before` hook always calls `my_mod_rw(..., 0)` (read). To enable writes, expose the `rw` field through `kpm_read` and pass it through.
3. **x86/32-bit unsupported.** The page-table walker reads `TCR_EL1` and `TTBR1_EL1` using ARM64 inline assembly and is not portable.
4. **`find_task_by_vpid` is used without RCU.** Production code should hold `rcu_read_lock()` around the lookup.

---

## Build Instructions

Prerequisites:
- Android NDK r27c (or compatible), installed at the path set in `Makefile`.
- KernelPatch SDK source tree checked out two levels above this directory (`KP_DIR = ../..`).

```bash
# Adjust KP_DIR and ANDROID_NDK in Makefile if your layout differs
make

# Output: memory.kpm
```

Load on device (requires KernelPatch):
```bash
kpatch load memory.kpm
```

---

## License

GPL v2 — see [LICENSE](LICENSE).
