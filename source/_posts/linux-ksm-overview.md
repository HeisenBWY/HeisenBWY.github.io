---
title: "KSM 如何发现并合并内容相同的匿名页？"
date: 2026-09-28T01:30:00+08:00
description: "从两棵内容寻址红黑树、ksmd 扫描游标与写保护换页三件事入手，拆解 KSM 的合并漏斗、私有反向映射与统计口径，并梳理 per-VMA 锁的优化方向。"
categories: ["OS"]
tags: ["Linux", "内存管理", "内核源码", "openEuler", "KSM"]
cover: /img/covers/linux-ksm-overview.svg
---

同一台宿主机上的多个进程，可能各自持有内容完全相同的匿名页。写时复制可以延续已有的共享，却不会主动寻找这些独立分配的重复页。KSM（Kernel Samepage Merging）做的就是这件事：**从已标记的合格映射里寻找内容相同的匿名页，把它们合并到一个共享物理页上。**

理解 KSM 只需要抓住三件事：

1. **两棵按页内容组织的红黑树**——stable 树存已合并的页，unstable 树存候选页；
2. **一个单内核线程 ksmd**——拿着全局唯一的扫描游标，逐进程、逐地址地巡视；
3. **写保护加换页**——合并时把页变成只读，再替换 PTE 指向共享页，写入时靠 COW 恢复私有副本。

{% note info no-icon %}
**研究基线**

扫描与合并路径以 openEuler `OLK-6.6` 的 `9c770f673dd4` 为例，并对照上游 `v6.6` 区分已有接口与发行版扩展。本文没有开启 KSM 做性能实验，后文的耗时数据来自补丁作者。
{% endnote %}

## 1. 怎么让一段内存被 KSM 盯上

需要同时满足两个条件：全局允许 ksmd 扫描，目标范围允许被合并。在提供 sysfs 接口的常见配置里，初始 `run` 为 0，发行版或服务也可能设为 1。仅设为 1 不会把整机匿名页都纳入扫描，已经打标但全局停扫也不会产生新合并。

应用侧打标有两条路，粒度不同：

| 比较项 | `madvise` 路径 | `prctl` 路径 |
|---|---|---|
| 接口 | `madvise(addr, len, MADV_MERGEABLE)` | `prctl(PR_SET_MEMORY_MERGE, 1)` |
| 粒度 | 指定区间（按 VMA 生效） | 当前地址空间中的兼容 VMA |
| 新 `mmap` 的内存 | 不覆盖，需再调一次 | 自动覆盖 |
| 取消 | `MADV_UNMERGEABLE` 撤并指定区间 | `prctl(PR_SET_MEMORY_MERGE, 0)` 撤并该模式启用的范围 |
| 引入版本 | 2.6.32 | 6.4 |

`madvise` 路径进入 `mm/ksm.c` 的 `ksm_madvise()`，给 VMA 设置 `VM_MERGEABLE` 标志；首次调用时经 `__ksm_enter()` 把这个 `mm_struct` 挂进 ksmd 的扫描链表。`prctl` 路径进入 `ksm_enable_merge_any()`，给 mm 设置 `MMF_VM_MERGE_ANY` 后，此后每次 `mmap` 都会经 `ksm_add_vma()` 自动给新 VMA 打标。

一个容易踩的坑：`madvise(MADV_MERGEABLE)` 可能跳过不兼容的 VMA，例如共享映射和 HugeTLB 映射。返回成功不代表整段都打上了标记，更不代表已经发生合并。在提供相应字段的内核上，可查看目标 `smaps` 条目的 `VmFlags` 是否含 `mg`。

该 openEuler 基线另有 cgroup 接口 `memory.ksm`，通过 `memcg_set_ksm_for_tasks()` 对组内当时可处理的进程批量启用或禁用进程级合并。它不是 cgroup 的持久继承策略，也不会因为一个独立进程后来迁入就自动给它打标。**已启用进程的 fork 是另一码事**，子进程可以继承父进程的合并设置。读取 `memory.ksm` 则汇总直属进程的统计，ksmd 的扫描仍然是全局的。

## 2. 核心数据结构：一个 mm 一条链，一棵树一个使命

`mm/ksm.c` 开头定义了三个关键结构，配合两张红黑树构成整个体系：

```text
ksm_mm_head (全局链表头)
   │
   ├── mm_slot (进程A) ── rmap_item ── rmap_item ── ...   ← 单链: 该进程所有被跟踪地址
   ├── mm_slot (进程B) ── rmap_item ── ...
   └── ...

stable 树 (按页内容排序)                unstable 树 (每轮扫描推倒重建)
   stable_node "KSM页的名片"              rmap_item "冷候选页"
     ├─ rmap_item (进程A, addr1)           (rb_node 挂树)
     ├─ rmap_item (进程C, addr2)
     └─ ...
```

- **`ksm_mm_slot`**：每个被跟踪的 mm 一个，串起该进程所有 `rmap_item`，并链在全局 `ksm_mm_head` 上。
- **`ksm_rmap_item`**：记录"某进程的某虚拟地址"当前的状态——上轮 checksum、是否在 unstable 树、是否已合并。地址低位复用为状态标志（`UNSTABLE_FLAG`、`STABLE_FLAG`）和轮次号。
- **`ksm_stable_node`**：代表一个已合并的 KSM 物理页，`kpfn` 指向页帧，`hlist` 挂着所有映射它的 rmap_item。

两棵树的分工是理解 KSM 的关键：

**stable 树索引已合并的页。** 映射经过写保护，进程写入时会走 COW，不会就地改掉其他进程共享的内容。stable 树不随每轮扫描重置，但节点仍可随回收、迁移等事件删除或调整。查到相同内容后，还要满足共享上限和并发检查，才可能复用现有页。

**unstable 树索引校验和没有变化的候选页。** 校验和只拿来与上次记录比较，不是内容相等的证明。候选页还可以被写入，所以树的按内容排序可能过时，导致漏掉本轮本可找到的候选。每次完整扫描重置 unstable 树，真正合并前还会在写保护后再次比较页内容。

并非每个被跟踪地址都在树里。rmap item 先作为地址记录挂在该 `mm` 的链上，通过筛选才进入 unstable 树，或在合并后关联 stable 节点。该基线的 sysfs 统计按以下方式估算剩余项：

```text
pages_volatile = ksm_rmap_items − pages_shared − pages_sharing − pages_unshared
```

`pages_volatile` 是这些计数的差值，不是直接测得的「热页总数」。有写入变化或没能通过其他检查的项都可能落在这里。计数非原子采样，该基线把暂时算出的负数截为 0。

## 3. ksmd 怎么扫：一个游标，断点续扫

ksmd 是 `ksm_init()` 里启动的**唯一**内核线程（`ps` 里名为 `ksmd`），主循环很朴素：

```text
ksm_scan_thread()
  → 持 ksm_thread_mutex，检查是否启用扫描且有待扫描的 mm
  → 若满足条件，ksm_do_scan(本轮配额)
  → 释放锁，按扫描间隔等待；停扫时等唤醒
```

三个经常被误解的行为：

**配额只计"真实页"**。`scan_get_next_rmap_item()` 用 `walk_page_range_vma()` 一次跨过整段没有 PTE 的地址空洞，直接定位下一个实际存在的匿名页——跳洞不消耗 `pages_to_scan` 配额。

**断点续扫**。全局的 `struct ksm_scan` 游标记住当前 mm slot、下一次开始查找的地址和 rmap 单链位置。配额用完后暂停，下一批从保存的位置继续；如果映射在这期间变化，就继续寻找当时仍符合条件的地址。

**配额跨进程连续消耗**。一个 mm 的 VMA 遍历完后，扫描就地跳到链表下一个 mm 继续（`scan_get_next_rmap_item()` 里的 `goto next_mm`），同一次配额内可以横跨多个进程。绕一整圈回到链表头时 `seqnr` 加一，下一圈开头清空重建 unstable 树。

还有一个细节：合并模式下，`__ksm_enter()` 把新 mm 插在**当前扫描位置前面**，也就是本轮已走过的一侧，通常等游标绕回来再扫描。这样可以给刚 fork、很快又会 exec 的进程留出时间，不急着为它建立 rmap 链。

## 4. 合并漏斗：每个页的五级筛选

对扫描到的每个页，`cmp_and_merge_page()` 按固定顺序过五级漏斗，每一级都在淘汰：

```text
被扫描的页
  │
  ├─① 查 stable 树命中 → 复用现成 KSM 页, rmap_item 挂上 hlist (最理想路径)
  │
  ├─② checksum 与上轮不同 → 热页, 更新记录后放弃
  │
  ├─③ checksum 等于全零页 → 尝试与 ZERO_PAGE 合并 (需 use_zero_pages=1)
  │
  ├─④ 查 unstable 树命中 → 两页合一, 新建 stable_node, 双双"上岸"
  │
  └─⑤ 都没命中 → 插入 unstable 树, 等下轮配对
```

几个值得展开的细节：

**重扫不一定先摘树。** 已正确关联 stable 节点的页有提前返回路径。其他候选在查 stable 树后清理自己的旧树归属，然后才按当前结果更新或尝试进入 unstable 树。

**零页合并不建 stable 节点。** checksum 命中只是触发尝试，`try_to_merge_one_page()` 仍会在写保护后验证内容。合并成功后 PTE 指向架构零页，普通匿名页扫描会跳过这类特殊 PTE。零页节省单独计数，上游 `v6.6` 已能在 `/proc/<pid>/ksm_stat` 看到 `ksm_zero_pages`。

**配对失败还有一次机会**。两个候选页属于同一个 THP 复合页时合并会失败，此时会尝试 `split_huge_page()` 拆开，留给下轮再试。

## 5. 合并那一瞬间：写保护、换 PTE、COW 兜底

真正"省内存"的动作分两步，都在 `try_to_merge_one_page()` 的调用链里：

**第一步，写保护和检查引用。** 需要更改 PTE 时，`write_protect_page()` 先用 `ptep_clear_flush()` 清除 PTE 并刷新翻译，再检查页引用是否符合预期。在该基线中，预期值包括映射计数、扫描持有的引用，以及可能存在的 swap cache 引用。发现额外引用就放弃本次合并。排他匿名页还要通过 `folio_try_share_anon_rmap_pte()` 的检查。

**第二步，比较内容并替换 PTE。** 两个新候选配对时，第一个页可先作为 KSM 页候选。另一个页在写保护后和它逐字节比较，`replace_page()` 在页表锁内用 `pte_same()` 确认原映射未变，再替换为指向共享页的 PTE。旧页失去一个映射和相应引用，其他引用也消失后才可释放。

之后写入这种私有映射，会触发写保护缺页，典型路径是 `do_wp_page()` → `wp_page_copy()`，为写入方创建私有副本。`ksm_might_need_to_copy()` 则用于 `do_swap_page()` 换入时判断是否需要复制。主动撤并走的是另一条路：该基线的 `break_ksm()` 用 `FAULT_FLAG_UNSHARE` 调用缺页处理来解除共享，并不会修改应用数据。

## 6. KSM 的私有反向映射

普通匿名页的反向映射（"这个物理页被谁映射"）走 anon_vma 链，但 KSM 页被 N 个**毫无亲缘关系**的进程映射，没有任何一个 anon_vma 能完整描述它。于是 KSM 劫持了 `page->mapping`——存的是 `(stable_node 指针 | PAGE_MAPPING_KSM)`，整条链变成：

```text
page → stable_node → hlist → 每个 rmap_item → (mm, address) → PTE
```

`rmap_walk_ksm()` 实现这条遍历，被页回收（`try_to_unmap`）、页迁移、内存故障（`collect_procs_ksm`）等所有"拿着物理页找 PTE"的子系统复用。有趣的是它**部分回归了 anon_vma**：rmap_item 里存着合并那一刻的 `anon_vma` 指针，从地址定位 VMA 仍然靠它；而且函数末尾会做第二遍遍历，专门覆盖 fork 出来的子进程——子进程的 PTE 复制自父进程，但 KSM 不为子进程建 rmap_item（懒策略），它们的映射藏在父进程 rmap_item 的 anon_vma 子树里。

`get_ksm_page()` 是这条链的"安检门"。stable_node 不持有页的引用计数（否则 swap/回收释放页要等 ksmd 转过来，可能几分钟），所以每次从 stable_node 取页都要验钥匙：核对 `page->mapping` 是否仍指回这个 stable_node，再用 `get_page_unless_zero` 拿引用。页被释放时 mapping 被清空，这一校验即失败，节点随之从树上摘除。

当 `merge_across_nodes=0` 时，stable 树按 NUMA 节点区分。发现已合并页换了节点后，可以先把对应元数据从旧树摘到 `migrate_nodes`，再由 stable 查找和合并路径处理其归属。每轮开头对该链做的是清理失效节点，不是把整条链重插一遍。

## 7. 统计口径与收益判断

全局计数在 `/sys/kernel/mm/ksm/`：

| 计数 | 含义 |
|---|---|
| `pages_shared` | 被共享的 KSM 物理页数，同样内容可能因共享上限而有多份 |
| `pages_sharing` | 因合并而省掉的页数量 |
| `pages_unshared` | 还没有合并、仍在检查的候选页 |
| `pages_volatile` | 被跟踪、但未落入上述统计的项 |
| `ksm_zero_pages` | 用架构共享零页替换的页数，另行统计 |
| `general_profit` | 估算节省的内存字节数，扣除 rmap item 开销 |

判断内存收益可以先读 `general_profit`。该基线用 `(pages_sharing + ksm_zero_pages) × PAGE_SIZE` 减去全部 rmap item 的字节数。它不是完整成本模型，不含所有额外元数据，也不反映扫描 CPU 开销、NUMA 局部性和后续 COW 的成本。`pages_sharing / pages_shared` 能描述共享程度，不能单独判定是否值得开启。

进程级看 `/proc/<pid>/ksm_stat`，上游 `v6.6` 已有这个入口。字段包括 `ksm_rmap_items`、`ksm_merging_pages`、`ksm_zero_pages` 和 `ksm_process_profit`。该 openEuler 基线还提供 `memory.ksm` 汇总组内直属进程。

## 8. 锁格局与正在发生的优化

在本文的基线里，`ksm_thread_mutex` 串行化扫描批次与部分全局控制操作，`ksm_mmlist_lock` 保护 mm 链表。先沿 `get_mergeable_page()`、`try_to_merge_with_ksm_page()` 和 `break_cow()` 看进程级 `mmap_read_lock(mm)` 从哪里进入，再看页锁和页表锁保护哪些更细的状态。这些锁不都属于同一个固定的嵌套层次。

进程级 `mmap_lock` 的竞争不局限于同一个 VMA，其他区域的 `mmap()/munmap()` 也可能与 ksmd 的读锁竞争。2026 年 9 月，Xu Xin 在 LKML 提议用 `find_mergeable_vma_locked()` 查找并只读锁目标 VMA，并让 `folio_walk_start()` 支持相应锁模式。补丁作者报告，在 4 个线程持续 mmap/munmap 干扰的微基准里，32 MiB 区域的合并耗时由 72.45 秒降到 36.61 秒，约缩短一半；无干扰时接近持平。这是作者的测试，不是本文实测。

这个提案的目标是缩小部分热点路径的锁范围，不是移除 KSM 的所有 `mmap_lock`。正确性仍取决于 VMA 生命期、页表遍历、加锁失败后的回退以及各路径的重试语义。这里引用的是邮件列表中报告的方案和数据，并不据此判断它已经进入本文的源码基线，也不把这一微基准外推到其他负载。

## 9. 怎么观察一台开了 KSM 的机器

下列命令只读。先确认 sysfs 是否提供 KSM，再读取现有字段。把示例中的 PID 换成目标进程的 PID。

```bash
uname -r
ksm=/sys/kernel/mm/ksm
for key in run full_scans pages_shared pages_sharing pages_unshared \
    pages_volatile ksm_zero_pages general_profit; do
    if [ -r "$ksm/$key" ]; then
        printf '%s: ' "$key"
        cat "$ksm/$key"
    fi
done

pid=12345
if [ -r "/proc/$pid/ksm_stat" ]; then
    cat "/proc/$pid/ksm_stat"
fi
```

`run=0` 表示停止扫描但保留现有合并，`run=1` 允许扫描，`run=2` 会停扫并尝试撤并。若要观察自己的测试负载，可在隔离环境里比较至少一次完整扫描前后的 `full_scans`、`pages_sharing` 和 `general_profit`，再结合 ksmd 的 CPU 时间与进程 PSS。使用相同的非零内容，才能把普通页去重与零页路径区分开。

## 10. 小结与下一步

一条主线串起来：**标记合格区域 → ksmd 断点续扫 → 优先查 stable 树 → 用校验和筛选新的配对候选 → 写保护、比较内容、替换 PTE → 写入时 COW**。stable 节点和 rmap item 把不同地址空间的映射联系起来，回查 VMA 时仍可用到 `anon_vma`。实际是否值得开启，要同时看节省的字节数和工作负载付出的扫描、跨节点访问与 COW 成本。

下一篇文章可以从两个方向继续：一是 `ksm_might_need_to_copy()` 与 swap 的交互（KSM 页换出后如何保持合并语义）；二是 smart KSM / `merge_across_nodes` 与 chain-dup 机制在超大共享下的行为。

## 参考

- 本地源码：`mm/ksm.c`、`include/linux/ksm.h`、`mm/memcontrol.c`（`memory.ksm`）、`fs/proc/base.c`（`ksm_stat`）
- [Linux 6.6 KSM 文档](https://docs.kernel.org/6.6/admin-guide/mm/ksm.html)，源码树中的位置是 `Documentation/admin-guide/mm/ksm.rst`。
- [Xu Xin 的 per-VMA 锁提案与测试数据](https://lkml.iu.edu/hypermail/linux/kernel/2609.1/09851.html)。
- [关联阅读：PSS 为什么要分摊共享页](/posts/linux-virtual-resident-physical-memory/)。
