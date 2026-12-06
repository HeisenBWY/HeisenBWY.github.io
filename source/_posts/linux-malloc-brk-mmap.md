---
title: "malloc、brk 与 mmap 是什么关系？"
date: 2026-10-02T12:00:00+08:00
description: "malloc 是 libc 的用户态分配器，brk 与 mmap 是它向内核要地址空间的两条系统调用路径。从 ptmalloc 的阈值、动态调整与两条归还路径出发，理解堆的增长与收缩边界。"
categories: ["OS"]
tags: ["Linux", "内存管理", "glibc", "内核源码", "openEuler"]
cover: /img/covers/linux-malloc-brk-mmap.jpg
---

用 `strace` 跟踪程序时，小块 `malloc()` 可能不产生任何系统调用，稍后却出现一次 `brk` 或 `mmap`。怎么知道这次分配走了哪条路？为什么 `free()` 之后 RSS 也不总是下降？

**`malloc()` 先尝试复用分配器已经持有的内存，不够用时才需要向内核拿新空间。** 以 glibc 为例，`brk` 可伸缩主堆，`mmap` 既可用于直接分配大块，也可用于给非主 arena 建堆。两次调用同样大小的 `malloc()`，不一定产生同样的系统调用。

{% note info no-icon %}
**研究基线**

分配策略对照 glibc 2.39 的 `malloc/malloc.c` 与 `malloc/arena.c`，内核侧对照 openEuler `OLK-6.6` 的 `458474c39f01`。阈值和 arena 的容量示例按常见 64 位构建讨论，不适用于其他分配器或所有 glibc 配置。
{% endnote %}

## 1. 先把三个名字放回正确的层

| 名字 | 所在层 | 回答的问题 |
| --- | --- | --- |
| `malloc` / `free` / `calloc` / `realloc` | libc 用户态 | 把大块内存切成小 chunk 复用，尽量少陷入内核 |
| `brk(2)`（`sbrk` 是它的 libc 增量封装） | 系统调用 | 移动 program break，伸缩 `[heap]` 这一段 |
| `mmap(2)` / `munmap(2)` | 系统调用 | 建立或撤除一个独立映射区间，可匿名可文件 |

`malloc()` 不是系统调用。线程缓存、空闲 bin 或 arena 顶部的空闲块若能满足请求，通常不用再申请新映射。只有分配器需要新空间时，才进入下一层；这也是为什么不能仅凭请求字节数预测 `strace` 会记录哪一次调用。

## 2. brk：只移动堆顶这一条线

program break 是进程数据段之后的一个边界地址，也就是堆的顶端。`brk(addr)` 把这个边界移动到 `addr`：升高则堆增长，降低则堆收缩。

```text
低地址                                        高地址
┌──────────┬────────┬─────────────┬──────────┐
│ 代码/只读 │  data   │    [heap]    │ （未映射） │
│   数据    │  bss    │  break 之下   │ break 之上 │
└──────────┴────────┴─────────────┴──────────┘
                              ↑
                       brk 只移动这一个顶端
```

在内核 6.6 的 `mm/mmap.c` 中，`SYSCALL_DEFINE1(brk)` 处理这个入口；增长路径调用 `do_brk_flags()`，检查权限和地址空间后，扩展（或新建）堆对应的匿名 VMA，并尝试与相邻区间合并。收缩路径则走解除映射的逻辑，把顶部地址区间连同页表项一起撤掉。

```bash
target_pid=$$
grep -F '[heap]' "/proc/$target_pid/maps"
```

普通进程在 `maps` 中通常有一段 `[heap]`，但不要把它的末端当成精确的 program break。VMA 边界以页为单位，break 可以停在页中间；VMA 也可能因权限修改而拆分。要看当前进程的字节级边界，可在程序内调用 `sbrk(0)`。读 `strace` 时还要区分 glibc 包装与内核返回值，原始 `brk` 系统调用成功返回新的 break，失败则返回原 break。

`brk` 的特点决定了它的适用面：

- **地址必须连续**。只能从当前堆顶往上长，不能在任意空闲位置插入。
- **只能从顶端伸缩**。中间的内存释放了，堆顶不动，堆就不缩。
- **元数据开销小**。整个堆通常就是一个 VMA，内核不需要为每次小分配登记新区间。

## 3. mmap：按需建立独立映射

`mmap` 的能力大得多：可以在地址空间里任意可用位置建立一段新映射，长度按页对齐，可以映射文件，也可以建立匿名的私有内存。malloc 用的是后一种：

```text
mmap(NULL, len, PROT_READ | PROT_WRITE,
     MAP_PRIVATE | MAP_ANONYMOUS, -1, 0)
```

对分配器来说，这条路的性质与 `brk` 相反：

- **直接映射的 chunk** 有独立的映射范围，glibc 可以把这一段单独解除，但内核仍可能把兼容的相邻区间合成一个 VMA。
- 释放这种 chunk 时，glibc 用 `munmap` 撤销映射。进程失去这段地址和相应的驻留记账，物理页何时可复用仍取决于其他引用。
- 但每次都要陷入内核，映射按页对齐，小对象用这条路浪费大。

所以要区分两种 `mmap` 用法：**给某个 chunk 单独建立映射**，以及**建立一段供 arena 继续切分的堆**。只有前者的 `free()` 能直接解除整块映射。

## 4. malloc 的分配路径与阈值

glibc 的 ptmalloc 把 arena 的堆组织成 chunk。相邻空闲 chunk 在适当时机可以合并，空闲块按大小进入不同的 bin，也可能先进入线程缓存。下面是简化的决策顺序：

```text
malloc(n)
 ├─ tcache、bin 或 top chunk 可以满足 → 复用已有空间
 └─ 需要新空间 → sysmalloc
      ├─ 满足阈值和计数条件 → 尝试直接 mmap chunk
      └─ 否则或尝试失败 → 按 arena 类型扩堆，必要时回退
```

阈值比较的是分配器内部已对齐、计入必要开销的 chunk 大小，而不是原样比较调用者传入的 `n`。常见配置如下：

| 参数 | 默认值（64 位） | 含义 |
| --- | --- | --- |
| `M_MMAP_THRESHOLD` | 初始 128 KiB | 在需要新空间时，优先尝试直接 mmap 的阈值 |
| `M_TRIM_THRESHOLD` | 初始 128 KiB | 主堆顶部空闲块自动触发收缩尝试的阈值 |
| `M_MMAP_MAX` | 65,536 | 同时存在的直接 mmap chunk 数量上限，不是进程一生可调用的次数 |

动态调整开启时，释放一个**大于当前阈值且未超过动态上限**的直接映射 chunk，分配器会更新两个值（见 `__libc_free()`）：

```text
mmap_threshold = 这个 chunk 的大小
trim_threshold = 2 × mmap_threshold
```

在常见的 LP64 构建中，`DEFAULT_MMAP_THRESHOLD_MAX` 是 32 MiB。比如释放一个约 1 MiB 的直接映射 chunk，可能让后续同尺寸请求改走堆；释放 64 MiB 的 chunk 则不会靠这条规则把阈值抬到 64 MiB。显式设置 `M_MMAP_THRESHOLD` 可以关闭动态调整。

## 5. free 的两条归还路径

`free` 的去向取决于 chunk 的来源：

| chunk 来源 | free 时发生什么 | 物理页/地址空间 |
| --- | --- | --- |
| 堆内普通 chunk | 标记空闲、与相邻空闲块合并、可能并入 top | 通常什么都不还，留待复用 |
| 直接 mmap chunk | `munmap` 该 chunk 的映射范围 | 撤销这段地址和该进程相应的驻留映射 |

主堆顶部连续空闲空间足够大时，glibc 可以尝试降低 break。[`malloc_trim(0)`](https://man7.org/linux/man-pages/man3/malloc_trim.3.html) 则是显式的**释放尝试**，并不保证成功。它既可能通过 `sbrk` 收缩堆顶，也可能用 `madvise` 丢弃空闲块中的整页。这后一种操作可以降低 RSS，而不缩小对应 VMA。

## 6. 为什么堆经常不收缩

把上面的规则合起来，就能解释“free 之后 `top`/RSS 不降”的常见困惑：

```text
低地址                                          高地址
┌─────────────┬───────────┬─────────┬───────────┐
│  已分配 chunk │  空闲空洞   │ 已分配    │ top chunk  │
└─────────────┴───────────┴─────────┴───────────┘
                ↑ 中间有已分配块挡着，堆顶不能越过它们收缩
```

- `brk` **只能从顶端收缩**。中间有在用 chunk 时，不能通过移动 break 撤销其下方的地址区间，但空闲块里满足条件的整页仍可能通过 `madvise` 归还。
- 即使顶端连成了大片空闲，也要**超过 trim 阈值**才真正调用 `sbrk` 收缩。
- 动态阈值上涨后，原本会 munmap 的大块被留在堆里，`free` 不再触发 `munmap`。
- break 收缩撤销的是堆顶对应的地址区间；即使不收缩，分配器也可能通过 `madvise` 释放部分驻留页。

这不一定是泄漏：同样的地址空间可能被后续分配复用。判断时看活跃分配及其调用栈是否持续增长，不要用单次 `free()` 后的 RSS 代替分配器分析。

## 7. 多线程：arena 把两条路都用上

主 arena 通常使用 `brk` 堆，也有回退路径。多线程下 glibc 可以创建非主 arena 来减少锁竞争。非主 arena 的堆通过 `mmap` 保留地址区间，再逐步启用可用部分。同一个 arena 可以跨多个这样的 heap，多个线程也能复用同一个 arena，并不是每线程固定一套。常见 64 位构建在未指定大页等选项时，保留区上限为 64 MiB；arena 数量可用 `MALLOC_ARENA_MAX` 调整。

因此，`maps` 中 `[heap]` 之外的匿名映射可能是非主 arena 的堆，也可能来自直接 mmap chunk、线程栈或程序自己的映射。单看一行的大小和地址，不足以给它归因。

## 8. 内核视角：两条路径最后都变成 VMA 操作

从内核看，两个入口的差异比想象中小：

| | `brk` 增长 | `mmap`（匿名私有） |
| --- | --- | --- |
| 实现位置 | `mm/mmap.c` 的 `do_brk_flags()` | `mm/mmap.c` 的 `mmap_region()` |
| 结果 | 扩展现有堆 VMA（或新建） | 建立映射，可新建 VMA 或与相邻区间合并 |
| 私有后备页 | 普通情况下不逐页预分配 | 普通情况下不逐页预分配 |
| 实际拿页 | 之后访问触发缺页，按需分配 | 同左 |

普通按需分配场景下，两条路径主要登记地址范围，首次访问才建立页级映射。这个分层可以接着看 [mmap 到 munmap 的三页实验](/posts/linux-mmap-munmap-lifecycle/)。

## 9. 实验：亲眼看一次两条路径

把代码保存为 `demo.c`。这个例子用 glibc 的 `mallopt()` 固定阈值，减少分配历史的干扰，并在每一步打印标记，便于区分加载器和实验本身的系统调用。

```c
#include <malloc.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>

static void pause_at(const char *stage)
{
    fprintf(stderr, "pid=%ld stage=%s\n", (long)getpid(), stage);
    (void)getchar();
}

int main(void)
{
    const size_t small_size = 4 * 1024;
    const size_t big_size = 4 * 1024 * 1024;
    if (!mallopt(M_MMAP_THRESHOLD, 128 * 1024)) {
        fputs("cannot set mmap threshold\n", stderr);
        return EXIT_FAILURE;
    }

    pause_at("before malloc");
    void *small = malloc(small_size);
    void *big = malloc(big_size);
    if (!small || !big) {
        fputs("malloc failed\n", stderr);
        free(small);
        free(big);
        return EXIT_FAILURE;
    }
    memset(small, 1, small_size);
    memset(big, 1, big_size);
    fprintf(stderr, "small=%p big=%p\n", small, big);
    pause_at("after touching both blocks");

    free(big);
    pause_at("after free(big)");
    free(small);
    return EXIT_SUCCESS;
}
```

编译后跟踪系统调用：

```bash
cc -std=c11 -O0 -Wall -Wextra -o demo demo.c
strace -e trace=brk,mmap,munmap,madvise ./demo
```

每按一次回车，程序进入下一阶段。第一条阶段标记之前的 `mmap` 多半来自程序启动，不要归到实验的 `malloc` 上。在普通 glibc 配置下，小块可以复用主堆，或者驱动一次扩堆；大块通常能观察到对应的 `mmap`，`free(big)` 时再看到相同范围的 `munmap`。没有安装 `strace` 时，也可以直接运行 `./demo`，在程序暂停时另开终端：

```bash
pid=12345    # 换成程序输出的 PID
cat "/proc/$pid/maps"
grep -E '^(Rss|Pss):' "/proc/$pid/smaps_rollup"
```

用程序打印的 `big` 地址定位 `maps` 中包含它的区间，再对照释放后该地址是否从映射中消失。不要在 `maps` 中搜索容量字符串，行首记录的是十六进制地址范围。RSS 看的是整个进程，适合确认趋势，不要求前后恰好相差 4 MiB。

**复核实测。** 在 x86-64 WSL2（Linux 5.10.16.3、glibc 2.39、4 KiB 基页）上，小块地址落在 `[heap]`，大块地址在另一段映射里，`free(big)` 后已查不到覆盖该大块地址的区间。这里验证的是 `/proc` 中的映射变化，不是 `strace` 采样结果。

{% note tip no-icon %}
**实验建议**

想观察动态阈值，可以删掉 `mallopt()`，确认环境没有设置对应的 tunable，再改成反复分配并释放约 1 MiB 的块。观察后续分配是否转向堆或复用已有 chunk，不要把一次现象当成所有 glibc 环境的固定输出。
{% endnote %}

## 10. 常见误区

- **“malloc 是系统调用”**：不是。它是 libc 函数，多数时候完全不陷入内核。
- **“free 一定把内存还给内核”**：对象先交还分配器。留作复用、丢弃驻留页和撤销地址区间是不同的结果。
- **“mmap 出来的 malloc 内存都可以逐块 munmap”**：直接映射 chunk 可以，非主 arena 内切出的普通 chunk 不可以。
- **“calloc 就是 malloc 加 memset”**：对 mmap 来的块，页本来就是零，calloc 可以跳过清零；小堆块仍需按需处理。语义上等价，成本不同。
- **“阈值是固定 128 KiB”**：只是初始值，会动态上涨到 32 MiB（64 位）。

## 参考与源码索引

- [glibc 2.39 malloc/malloc.c](https://github.com/bminor/glibc/blob/glibc-2.39/malloc/malloc.c)：`sysmalloc()`、动态阈值、`free()` 与 trim 路径。
- [glibc 2.39 malloc/arena.c](https://github.com/bminor/glibc/blob/glibc-2.39/malloc/arena.c)：`HEAP_MAX_SIZE`、多线程 arena 的建立。
- [GNU C Library 手册：Memory Allocation](https://www.gnu.org/software/libc/manual/html_node/Memory-Allocation-and-C.html)：分配器行为总览。
- [brk(2)](https://man7.org/linux/man-pages/man2/brk.2.html)、[mmap(2)](https://man7.org/linux/man-pages/man2/mmap.2.html)、[malloc(3)](https://man7.org/linux/man-pages/man3/malloc.3.html)、[mallopt(3)](https://man7.org/linux/man-pages/man3/mallopt.3.html) 手册页。
- 内核 `mm/mmap.c`（openEuler OLK-6.6）：`SYSCALL_DEFINE1(brk)`、`do_brk_flags()`、`mmap_region()`。
- 关联阅读：[全景入门里的 VMA 与页表](/posts/linux-memory-management-overview/)和[虚拟内存与 RSS 的统计区别](/posts/linux-virtual-resident-physical-memory/)。
