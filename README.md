# kpm_kread — 内核物理内存读写模块

> **适用平台**：Android ARM64  
> **作者**：溺  
> **版本**：1.0.0  
> **许可证**：GPL v2

---

## 一、项目概述

`kpm_kread` 是一个基于 [KernelPatch](https://github.com/bmax121/KernelPatch) 框架开发的 **KPM（Kernel Patch Module）**，运行于 Android ARM64 设备内核态。其核心功能是：

- 通过进程 PID 和虚拟地址，将用户空间虚拟地址转换为内核物理地址；
- 在内核态直接读写目标进程的物理内存，绕过常规内存保护；
- 通过 Hook `ioctl` 系统调用提供用户态调用接口；
- 使用随机密钥（`key_vertify`）和随机命令号（`ioctl_cmd`）进行身份验证，防止未授权访问。

---

## 二、目录结构

```
kpm_kread/
├── memory.c      # 核心源代码（唯一 C 源文件）
├── Makefile      # 构建脚本（依赖 Android NDK + KernelPatch 头文件）
├── readme        # 简短说明
└── LICENSE       # GPL v2 许可证
```

---

## 三、源码详细分析（memory.c）

### 3.1 模块元信息

```c
KPM_NAME("kpm_kread");
KPM_VERSION("1.0.0");
KPM_LICENSE("GPL v2");
KPM_AUTHOR("溺");
KPM_DESCRIPTION("https://github.com/niqiuqiux/kpm_kread");
```

通过 KernelPatch 框架提供的宏声明模块的基本信息，类似 Linux 内核模块的 `MODULE_NAME` 等宏。

---

### 3.2 内核函数动态查找宏

```c
#define kfunc_match(func)  ...
#define kvar_match(var)    ...
```

KernelPatch 不直接链接内核符号，而是在运行时通过符号名查找。这两个宏封装了查找逻辑：
- 若查找失败，打印错误日志并将 `init_error` 置为 `true`，模块初始化最终会返回失败。

用到的内核函数：

| 函数名 | 用途 |
|---|---|
| `sprintf` | 格式化字符串（用于生成 key 输出）|
| `find_task_by_vpid` | 通过 PID 找到 `task_struct` |
| `get_task_mm` | 获取进程的 `mm_struct`（内存描述符）|
| `mmput` | 释放 `mm_struct` 引用计数 |
| `__arch_copy_to_user` | 内核→用户空间数据拷贝 |
| `__arch_copy_from_user` | 用户→内核空间数据拷贝 |
| `get_pid_task` | 通过 `pid` 结构体获取 `task_struct` |

---

### 3.3 辅助工具函数

#### `hex_to_u64`
将十六进制字符串（支持 `0x` / `0X` 前缀）解析为 `uint64_t`，用于解析用户传入的地址参数。

#### `find_char_position`
在字符串中查找指定字符首次出现的位置，返回索引（未找到返回 -1）。

#### `str_to_positive_int`
将字符串解析为正整数，遇到非数字字符即停止（类似 `atoi` 的简化版）。

#### `kbasename`
提取路径字符串中最后一个 `/` 之后的文件名部分（调用内核 `strrchr`）。

---

### 3.4 页表遍历与物理地址转换

#### 全局配置变量

```c
u64 kvar_def(memstart_addr);   // 物理内存起始地址（从内核变量读取）
u64 CONFIG_ARM64_VA_BITS;      // 虚拟地址位宽（从 TCR_EL1 读取）
uint64_t phys_offset;          // 物理偏移
uint64_t page_offset;          // 内核虚拟地址空间起始
uint64_t page_shift_;          // 页大小对应的位移（4K→12, 16K→14, 64K→16）
uint64_t page_level_;          // 页表级数
uint64_t PAGE_SIZE;            // 页大小
uint64_t PAGE_SIZE_MASK;       // 页对齐掩码
```

#### `pgtable_init()`

在模块初始化时读取 ARM64 系统寄存器，动态确定当前内核的分页配置：

1. **读取 `TCR_EL1`**：从中提取 `T1SZ`（决定内核虚拟地址位宽）和 `TG1`（决定页大小）；
2. **计算 `page_shift_`**：`TG1=0` → 4KB，`TG1=1` → 16KB，`TG1=3` → 64KB；
3. **计算 `page_level_`**：根据地址位宽和页大小确定页表级数（3级或4级）；
4. **计算 `page_offset`**：区分内核版本（Linux 5.x 与 4.x 的计算方式不同）；
5. **读取 `memstart_addr`**：从内核变量获取物理内存起始地址；
6. **读取 `TTBR1_EL1`**：获取内核页表基址（`baddr`，供后续页表遍历使用）。

#### `pgtable_to_tkpa(pgd, va)` — 虚拟地址→内核物理地址

核心页表遍历逻辑，手动模拟 ARM64 MMU 的地址翻译过程：

```
输入：pgd（进程页全局目录虚拟地址），va（目标虚拟地址）
输出：tkpa（对应的内核物理地址）
```

遍历流程（以4级页表为例）：

```
PGD → PUD → PMD → PTE
  ↓     ↓     ↓     ↓
  遇到 block descriptor (0b01) → 大页映射，提前退出
  遇到 table descriptor (0b11) → 继续下一级
  遇到 invalid (0b00/0b10) → 映射不存在，返回 0
```

最终通过页内偏移计算出精确的物理地址。

---

### 3.5 内存读写核心函数 `my_mod_rw`

```c
int my_mod_rw(int pid, uint64_t va, size_t len, void *__user out, int rw)
```

| 参数 | 说明 |
|---|---|
| `pid` | 目标进程 PID |
| `va` | 目标进程的用户态虚拟地址 |
| `len` | 操作数据长度（限制在一页内） |
| `out` | 用户空间缓冲区（读取时为输出，写入时为输入）|
| `rw` | 0 = 读取，1 = 写入 |

**执行流程：**

1. `find_task_by_vpid(pid)` → 获取目标进程 `task_struct`；
2. `get_task_mm(task)` → 获取内存描述符 `mm_struct`；
3. 从 `mm_struct` 读取 `pgd`（页全局目录）字段；
4. 调用 `pgtable_to_tkpa` 将目标虚拟地址翻译为内核物理地址；
5. 通过 `phys_to_virt_` 将物理地址转换为内核虚拟地址；
6. 根据 `rw` 标志调用 `__arch_copy_to_user`（读）或 `__arch_copy_from_user`（写）；
7. 操作完成后调用 `mmput` 释放 mm 引用计数。

> **注意**：当前实现每次调用最多操作一页（`PAGE_SIZE`）内的连续数据，跨页读写需要上层分多次调用。

---

### 3.6 安全验证机制

```c
void init_cmd(void)
{
    key_vertify = get_random_u64();   // 随机 64 位密钥
    ioctl_cmd   = get_random_u64();   // 随机 ioctl 命令号
}
```

模块初始化时生成两个随机值：
- `key_vertify`：用于验证调用方身份；
- `ioctl_cmd`：动态 ioctl 命令号，防止固定命令被猜测。

用户态通过 `syscall_hook_control0` 接口发送 `"get_key"` 命令，可获取 `"key-cmd"` 格式的字符串。

---

### 3.7 KPM 生命周期

| 宏 | 对应函数 | 说明 |
|---|---|---|
| `KPM_INIT` | `syscall_hook_demo_init` | 模块加载：初始化密钥、页表配置、查找内核符号、安装 ioctl Hook |
| `KPM_CTL0` | `syscall_hook_control0` | 控制接口：目前支持 `get_key` 命令 |
| `KPM_EXIT` | `syscall_hook_demo_exit` | 模块卸载：移除 ioctl Hook |

---

### 3.8 ioctl Hook

```c
hook_err_t err = fp_hook_syscalln(__NR_ioctl, 3, _before, 0, 0);
```

Hook 了 `ioctl` 系统调用（3个参数），`_before` 回调函数在系统调用执行前触发。当前仓库中 `_before` 函数体为空，仅作为框架占位——完整的 ioctl 命令分发与内存读写调用逻辑由使用者根据实际需求实现。

---

### 3.9 通信数据结构

```c
struct kpm_read {
    uint64_t key;    // 身份验证密钥
    int pid;         // 目标进程 PID
    int size;        // 读写数据大小
    uint64_t addr;   // 目标虚拟地址
    void *buffer;    // 数据缓冲区（用户空间指针）
};
```

该结构体定义了用户态与内核模块之间通过 ioctl 传递的请求格式。

---

## 四、构建方式

需要准备：
- [Android NDK](https://developer.android.com/ndk)（推荐 r27c, `aarch64-linux-android31-clang`）
- [KernelPatch](https://github.com/bmax121/KernelPatch) 源码，并将 `KP_DIR` 指向其根目录

```bash
export KP_DIR=/path/to/KernelPatch
make
```

产物为 `memory.kpm`，通过 KernelPatch 的加载工具安装到设备。

---

## 五、已知问题与代码说明

1. `my_mod_rw` 单次调用只处理一页以内的数据（最多 `PAGE_SIZE` 字节），跨页读写需要调用方循环处理；
2. `_before`（ioctl pre-hook）函数体为空，完整的命令分发逻辑需自行补充；
3. 本仓库为"最初版"，仅开源了物理内存读写的核心实现，不包含完整的用户态调用示例。

---

## 六、免责声明

本项目仅供学习与研究使用，请遵守当地法律法规，禁止用于任何非法用途。
