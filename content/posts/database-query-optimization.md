---
title: "数据库查询优化：执行计划、索引与统计信息"
description: "慢查询到底慢在哪。本文从 EXPLAIN 执行计划树读起，讲清 cost 四个数字的含义与 Seq Scan/Index Scan/Bitmap Scan 的选择逻辑，再讲多列索引的左前缀与 skip scan、索引如何与 ORDER BY/LIMIT 协作，最后深入统计信息与扩展统计（函数依赖、ndistinct、mcv）如何修正行数估算，并给出一套从观测到修复的完整排查清单。"
date: 2026-11-29
categories: ["开发者工具"]
tags: ["数据库", "查询优化", "索引", "执行计划"]
---

## 引言：慢查询不是玄学，是估算和现实脱节

数据库优化的日常通常是这几句对话：

- 「这条 SQL 昨天还是 5 毫秒，今天突然 3 秒了」；
- 「表只有几十万行，全表扫描一下不是很正常吗？」；
- 「我明明建了索引，为什么执行计划还是 Seq Scan？」；
- 「加了复合索引，查询快了，但写入变慢了，到底值不值？」；
- 「EXPLAIN 出来的 cost 到底是 445，这是毫秒吗？」。

这些问题几乎都指向同一个核心：**查询优化器是基于估算行数做决策的，而估算错了，决策就必然错。**

数据量小的时候，错误的估算也无所谓——扫全表也就几十毫秒。等到数据量涨上去、或者热点数据被缓存住/没被缓存住的差异显现出来，估算误差就会被放大成几十倍的真实性能差异。**优化查询的实质，就是让优化器的估算接近现实。**

本文按这个逻辑展开：

1. **第一节**：读懂执行计划树——每个节点在干什么，cost 四个数字怎么算；
2. **第二节**：扫描方式的选择逻辑——Seq Scan / Index Scan / Bitmap Heap Scan 各自在什么条件下胜出；
3. **第三节**：连接算法的选择——Nested Loop / Hash Join / Merge Join，以及 `Materialize`、`Join Filter` 这些容易看错的节点；
4. **第四节**：索引设计——左前缀规则、skip scan、覆盖索引、索引与排序的配合；
5. **第五节**：统计信息——单列统计、扩展统计（函数依赖 / ndistinct / mcv），以及为什么 `ANALYZE` 之后计划会变；
6. **第六节**：一套可复现的排查清单——从观测到定位到修复到验证。

全文区分三类陈述：**已确认**（有 PostgreSQL 19 / SQLite 官方文档直接支撑）、**工程经验**（社区常见做法，随版本与场景变化）、**待验证**（需要你在自己的环境上测）。事实依据以 PostgreSQL 19 官方文档（EXPLAIN、Using EXPLAIN、Statistics Used by the Planner、Multicolumn Indexes）与 SQLite 官方文档（Query Planning）为准。

## 一、先学会读执行计划树

### 1.1 计划是一棵树，缩进代表层级

PostgreSQL 的 `EXPLAIN` 输出是一棵**计划树**：叶子节点是扫描节点（从表里取原始行），上层节点做连接、聚合、排序。每个节点输出的行数会作为输入喂给父节点。

最简单的一条：

```sql
EXPLAIN SELECT * FROM tenk1;

                         QUERY PLAN
-------------------------------------------------------------
 Seq Scan on tenk1  (cost=0.00..445.00 rows=10000 width=244)
```

这条查询没有 `WHERE`，必须读完所有行，所以优化器选了顺序扫描。官方的 `tenk1` 测试表有 10000 行。

### 1.2 cost 括号的四个数字

`(cost=0.00..445.00 rows=10000 width=244)` 这四个值，从左到右是：

| 位置 | 含义 | 说明 |
| --- | --- | --- |
| 第一个数字 | **启动成本** | 在能返回第一行之前消耗的成本（例如排序节点里排序的时间） |
| 第二个数字 | **总成本** | 把该节点**跑完**、取回全部行的成本 |
| 第三个数字 | **预计输出行数** | 该节点输出的行数，不是扫描行数 |
| 第四个数字 | **平均行宽（字节）** | 每行输出的平均字节数 |

三个必须记住的点：

1. **cost 单位不是毫秒**。官方文档明确说 cost 是「任意单位，惯例上等同于磁盘页读取次数」。默认 `seq_page_cost = 1.0`，其他 cost 参数相对它设定。**445 不是 445 毫秒**。
2. **父节点的 cost 包含所有子节点的 cost**。优化器最小化的是最顶层节点的总成本。
3. **cost 不包含把结果转成文本、再发给客户端的时间**。优化器不把这些算进去，因为它无法通过换计划来改变这部分成本。

### 1.3 cost 是怎么算出来的

官方给出了 `tenk1` 这个例子的完整推算过程：

```
SELECT relpages, reltuples FROM pg_class WHERE relname = 'tenk1';
--  relpages | reltuples
--       345 |     10000
```

计算公式是：

```
cost = (磁盘页读取数 × seq_page_cost) + (扫描行数 × cpu_tuple_cost)
     = (345 × 1.0) + (10000 × 0.01)
     = 445
```

**这就是「cost 是页读取单位」的由来**——它就是一个以页读为主的线性成本模型。

### 1.4 rows 是「输出行数」，不是「扫描行数」

这是最容易读错的一个数字。带过滤条件时：

```sql
EXPLAIN SELECT * FROM tenk1 WHERE unique1 < 7000;

                         QUERY PLAN
------------------------------------------------------------
 Seq Scan on tenk1  (cost=0.00..470.00 rows=7000 width=244)
   Filter: (unique1 < 7000)
```

注意两件事：

- `rows=7000` 是**输出的行数**（过滤后）；
- 但 cost 从 445 **升到了 470**，因为扫描仍然是全部 10000 行，还要多付 10000 × `cpu_operator_cost` 的过滤判断成本。

**Filter 不减少扫描量，只减少输出行数，代价还可能上升。** 这是本文要反复用到的一个直觉。

### 1.5 EXPLAIN 的选项表

PostgreSQL 19 的 `EXPLAIN` 支持这些选项：

```sql
EXPLAIN ( option [, ...] ) statement
```

| 选项 | 作用 | 默认值 |
| --- | --- | --- |
| `ANALYZE` | **真正执行语句**并输出实际运行时统计 | FALSE |
| `VERBOSE` | 输出每个节点的输出列列表、schema 限定名等 | FALSE |
| `COSTS` | 输出 startup/total cost、rows、width | TRUE |
| `SETTINGS` | 输出影响计划的、且与内置默认值不同的配置项 | FALSE |
| `GENERIC_PLAN` | 对含 `$1` 占位符的语句生成**通用计划** | FALSE |
| `BUFFERS` | 输出缓冲区使用统计（hit/read/dirtied/written） | 随 ANALYZE 开启 |
| `SERIALIZE` | 测量结果序列化成文本/二进制的开销 | NONE |
| `WAL` | 输出 WAL 记录数、全页映像(fpi) 数量与字节数 | FALSE |
| `TIMING` | 输出每个节点的启动时间与耗时 | TRUE |
| `SUMMARY` | 输出汇总信息（Planning Time / Execution Time 等） | 随 ANALYZE 开启 |
| `MEMORY` | 输出计划阶段的内存占用 | FALSE |
| `IO` | 输出预取队列与 I/O 请求统计 | FALSE |
| `FORMAT` | 输出格式：`TEXT`/`XML`/`JSON`/`YAML` | TEXT |

**给脚本用的必须是 `FORMAT JSON`**——文本格式给人看，JSON/XML/YAML 给程序解析。

### 1.6 EXPLAIN ANALYZE 会真的执行语句

官方文档用 Important 标注：

> 语句在 `ANALYZE` 选项下会被真正执行。虽然 `EXPLAIN` 会丢弃 `SELECT` 本该返回的结果，但语句的**其他副作用会照常发生**。

所以对写操作，官方给的标准姿势是包在事务里回滚：

```sql
BEGIN;
EXPLAIN ANALYZE UPDATE tenk1 SET hundred = hundred + 1 WHERE unique1 < 100;
ROLLBACK;
```

**在生产库上直接 `EXPLAIN ANALYZE UPDATE/DELETE` 是危险操作。** 这一条要当成硬规矩。

### 1.7 EXPLAIN ANALYZE 输出里最该看的三行

```sql
EXPLAIN ANALYZE SELECT *
FROM tenk1 t1, tenk2 t2
WHERE t1.unique1 < 10 AND t1.unique2 = t2.unique2;

                                                      QUERY PLAN
-------------------------------------------------------------------
 Nested Loop  (cost=4.65..118.50 rows=10 width=488) (actual time=0.017..0.051 rows=10.00 loops=1)
   Buffers: shared hit=36 read=6
   ->  Bitmap Heap Scan on tenk1 t1  (cost=4.36..39.38 rows=10 width=244) (actual time=0.009..0.017 rows=10.00 loops=1)
         Recheck Cond: (unique1 < 10)
         Heap Blocks: exact=10
         Buffers: shared hit=3 read=5 written=4
         ->  Bitmap Index Scan on tenk1_unique1  (cost=0.00..4.36 rows=10 width=0) (actual time=0.004..0.004 rows=10.00 loops=1)
               Index Cond: (unique1 < 10)
               Index Searches: 1
               Buffers: shared hit=2
   ->  Index Scan using tenk2_unique2 on tenk2 t2  (cost=0.29..7.90 rows=1 width=244) (actual time=0.003..0.003 rows=1.00 loops=10)
         Index Cond: (unique2 = t1.unique2)
         Index Searches: 10
         Buffers: shared hit=24 read=6
 Planning:
   Buffers: shared hit=15 dirtied=9
 Planning Time: 0.485 ms
 Execution Time: 0.073 ms
```

官方明确指出：**最该关注的通常是估算行数是否接近真实值**。在这个例子里估算完全命中，但官方说「这在实践中相当罕见」。

三个要点：

- **`actual time` 是毫秒，`cost` 是任意单位**，两者不会对得上；
- **`loops` 是该节点的执行次数**，`actual time` 和 `rows` 是**每次执行的平均值**。要看总量必须乘以 `loops`。上例中 `tenk2` 的索引扫描跑了 10 次，平均每次 0.003ms、1 行，总计 0.030ms、10 行；
- **Planning Time 与 Execution Time 是分开的**。Planning Time 是从解析后生成计划的时间（不含解析和重写），Execution Time 包含执行器启停与触发器执行，不含解析、重写、计划时间。

### 1.8 Buffers：把「慢」翻译成「IO 了多少页」

`BUFFERS` 选项输出的 buffer 统计是这个维度最有价值的指标：

| 字段 | 含义 |
| --- | --- |
| `shared hit=N` | 从共享缓冲区命中，避免了 N 次磁盘读 |
| `shared read=N` | 需要从操作系统/磁盘读 N 个块 |
| `dirtied=N` | 本次修改了 N 个原本干净的块 |
| `written=N` | N 个脏块被本后端刷出缓存 |
| `local *` | 临时表/临时索引的块 |
| `temp read/written` | 排序、哈希、Materialize 用到的临时块 |

**上层节点显示的数字包含其所有子节点。** 文本格式只打印非零值。

一个实用的判读方式：

- `hit` 很高、`read` 很低 → 数据在缓存里，慢的原因不是磁盘 IO，要往 CPU/锁/网络方向查；
- `read` 很高 → 真的在做磁盘 IO，考虑加索引把扫描量降下来，或者数据量本身太大；
- `temp written` 很高 → 排序或哈希溢写到了磁盘，通常是 `work_mem` 不够或者数据量太大。

### 1.9 EXPLAIN 的几个 Caveats

官方文档专门用一小节讲了 `EXPLAIN` 的局限，这些在排查时要牢记：

1. **`EXPLAIN ANALYZE` 的计时本身有开销**。官方说开销可能相当可观，在 `gettimeofday()` 慢的机器上更明显。只关心行数时可以用 `TIMING OFF`。
2. **结果不能外推到差异很大的场景**。玩具大小表的结果不能套到大表上，因为「优化器的成本估算不是线性的」。极端例子：只占一个磁盘页的表，无论有没有索引都几乎总是顺序扫描。
3. **cost 估算不包含网络传输与序列化开销**（除非显式开 `SERIALIZE`）。
4. **被 `LIMIT` 截断的节点，其估算仍按跑完计算**。这是显示方式差异，不是估算错误。
5. **Merge Join 的行数可能虚高**：外侧若有重复键，内侧会被备份并重扫，`EXPLAIN ANALYZE` 会把这些重复输出算作真实的新行。
6. **BitmapAnd / BitmapOr 节点的 actual rows 恒为 0**，这是实现限制，不是数据问题。
7. **有些计划节点会被直接省略**，取而代之的是 `Subplans Removed: N` 标注（目前只出现在分区表的 Append / MergeAppend 子节点上）。

## 二、扫描方式的选择逻辑

### 2.1 三种基本扫描

| 扫描节点 | 做什么 | 典型场景 |
| --- | --- | --- |
| `Seq Scan` | 从头到尾读整张表，逐行判断条件 | 需要读大部分行；表只有几页 |
| `Index Scan` | 按索引顺序定位并**逐条回表**取行 | 命中的行很少（个位数到几十行） |
| `Bitmap Heap Scan` | 先用索引收集所有命中的行号，排序后**批量回表** | 命中的行较多且分散 |

### 2.2 Seq Scan 什么时候是对的

`tenk1` 的顺序扫描成本是 445。当条件更严格时，优化器改用位图扫描：

```sql
EXPLAIN SELECT * FROM tenk1 WHERE unique1 < 100;

                                  QUERY PLAN
--------------------------------------------------------------------
 Bitmap Heap Scan on tenk1  (cost=5.06..224.98 rows=100 width=244)
   Recheck Cond: (unique1 < 100)
   ->  Bitmap Index Scan on tenk1_unique1  (cost=0.00..5.04 rows=100 width=0)
         Index Cond: (unique1 < 100)
```

**为什么不是 Index Scan？** 官方解释得很清楚：位图扫描是**两段式**的——子节点走索引找到行所在的位置，上层节点再把这些位置按物理顺序排序后再回表，从而最小化随机页读取。「位图」指的就是这个排序机制。

而简单索引扫描是**按索引顺序**回表的，读取成本更高，但因为命中的行太少，排序行号反而划不来。

### 2.3 Index Scan 的两个胜出理由

```sql
EXPLAIN SELECT * FROM tenk1 WHERE unique1 = 42;

                                 QUERY PLAN
-------------------------------------------------------------------
 Index Scan using tenk1_unique1 on tenk1  (cost=0.29..8.30 rows=1 width=244)
   Index Cond: (unique1 = 42)
```

官方给出的两条理由：

1. **命中行数极少**——「你最常看到这种计划类型是查询只取一行的时候」；
2. **`ORDER BY` 的顺序与索引顺序一致**——此时不需要额外的排序步骤。加个 `ORDER BY unique1` 会用同一个计划，因为索引已经隐式提供了所需顺序。

**「索引同时满足 WHERE 和 ORDER BY」是性价比最高的一种索引设计。**

### 2.4 Index Cond 与 Filter 的区别

这是执行计划里最需要分清的一对标注：

```sql
EXPLAIN SELECT * FROM tenk1 WHERE unique1 < 100 AND stringu1 = 'xxx';

                                  QUERY PLAN
--------------------------------------------------------------------
 Bitmap Heap Scan on tenk1  (cost=5.04..225.20 rows=1 width=244)
   Recheck Cond: (unique1 < 100)
   Filter: (stringu1 = 'xxx'::name)
   ->  Bitmap Index Scan on tenk1_unique1  (cost=0.00..5.04 rows=100 width=0)
         Index Cond: (unique1 < 100)
```

| 标注 | 位置 | 语义 |
| --- | --- | --- |
| `Index Cond` | 索引扫描节点上 | 条件在**索引内部**求值，可以缩小索引扫描范围 |
| `Recheck Cond` | 位图堆扫描上 | 索引给出了候选行，但最终判定要回表后重做一次 |
| `Filter` | 扫描节点上 | 条件在**取到行之后**才判断，不减少任何扫描量 |

新加的 `stringu1 = 'xxx'` 把输出行数从 100 降到 1，但因为 `tenk1_unique1` 索引里没有 `stringu1`，这个条件无法作为索引条件，只能当过滤器，**成本反而略微上升**（5.06 → 5.04 换成 5.04 → 5.04，但总成本 224.98 → 225.20）。

### 2.5 BitmapAnd 与 BitmapOr：多个索引合并

当 WHERE 涉及多个各自有索引的列时，优化器可能合并多个位图：

```sql
EXPLAIN SELECT * FROM tenk1 WHERE unique1 < 100 AND unique2 > 9000;

                                     QUERY PLAN
-------------------------------------------------------------------
 Bitmap Heap Scan on tenk1  (cost=25.07..60.11 rows=10 width=244)
   Recheck Cond: ((unique1 < 100) AND (unique2 > 9000))
   ->  BitmapAnd  (cost=25.07..25.07 rows=10 width=0)
         ->  Bitmap Index Scan on tenk1_unique1  (cost=0.00..5.04 rows=100 width=0)
               Index Cond: (unique1 < 100)
         ->  Bitmap Index Scan on tenk1_unique2  (cost=0.00..19.78 rows=999 width=0)
               Index Cond: (unique2 > 9000)
```

官方的提醒很实在：**这需要访问两个索引，所以相比只用其中一个索引、把另一个条件当过滤器，不一定是赚的。** 改变范围大小，计划就会变。

### 2.6 LIMIT 会彻底改变计划

同一批条件，加上 `LIMIT` 之后：

```sql
EXPLAIN SELECT * FROM tenk1 WHERE unique1 < 100 AND unique2 > 9000 LIMIT 2;

                                     QUERY PLAN
--------------------------------------------------------------------
 Limit  (cost=0.29..14.28 rows=2 width=244)
   ->  Index Scan using tenk2_unique2 on tenk2  (cost=0.29..70.27 rows=10 width=244)
         Index Cond: (unique2 > 9000)
         Filter: (unique1 < 100)
```

计划从位图扫描变成了简单索引扫描。原因：位图扫描的**启动成本**躲不掉，而 `LIMIT 2` 只需要两三行，用索引直接顺序取更快。

**这解释了为什么「加个 LIMIT 就快了」不是玄学**——优化器对 `LIMIT` 的成本模型有专门的插值处理。

同时注意：`Index Scan` 节点上的 cost 和 rows 仍按「跑完」计算，但 `Limit` 节点的成本才是这条查询的真实估计成本。

### 2.7 ORDER BY 的三种处理方式

**方式一：隐式利用索引顺序**

```sql
EXPLAIN SELECT * FROM tenk1 ORDER BY unique1;
-- Index Scan using tenk1_unique1 on tenk1
```

**方式二：显式 Sort 节点**

```sql
EXPLAIN SELECT * FROM tenk1 ORDER BY unique1;

                            QUERY PLAN
-------------------------------------------------------------------
 Sort  (cost=1109.39..1134.39 rows=10000 width=244)
   Sort Key: unique1
   ->  Seq Scan on tenk1  (cost=0.00..445.00 rows=10000 width=244)
```

注意这里成本从 445 涨到 1134——**排序是要付代价的**。

**方式三：Incremental Sort（增量排序）**

```sql
EXPLAIN SELECT * FROM tenk1 ORDER BY hundred, ten LIMIT 100;

                                              QUERY PLAN
-------------------------------------------------------------------
 Limit  (cost=19.35..39.49 rows=100 width=244)
   ->  Incremental Sort  (cost=19.35..2033.39 rows=10000 width=244)
         Sort Key: hundred, ten
         Presorted Key: hundred
         ->  Index Scan using tenk1_hundred on tenk1  (cost=0.29..1574.20 rows=10000 width=244)
```

`Presorted Key: hundred` 表示索引已经保证了 `hundred` 的顺序，只需要对同一 `hundred` 分组内部再按 `ten` 排序。

官方列出了增量排序的收益：**可以在整个结果集排完之前就返回元组**（这对 `LIMIT` 查询尤其关键）、**降低内存占用**、**减少排序溢写到磁盘的概率**；代价是把结果集拆成多个批次带来的额外开销。

## 三、连接算法的选择

### 3.1 三种连接算法

| 算法 | 机制 | 适合 |
| --- | --- | --- |
| `Nested Loop` | 对外侧的每一行，用内侧索引再查一次 | 外侧行数少、内侧有索引 |
| `Hash Join` | 一侧建哈希表，另一侧逐行探测 | 等值连接、需要读全表 |
| `Merge Join` | 两侧都按连接键有序，归并推进 | 两侧都已有序（常见于索引扫描） |

### 3.2 Nested Loop 与它的成本模型

```sql
EXPLAIN SELECT *
FROM tenk1 t1, tenk2 t2
WHERE t1.unique1 < 10 AND t1.unique2 = t2.unique2;

                                      QUERY PLAN
-------------------------------------------------------------------
 Nested Loop  (cost=4.65..118.50 rows=10 width=488)
   ->  Bitmap Heap Scan on tenk1 t1  (cost=4.36..39.38 rows=10 width=244)
         Recheck Cond: (unique1 < 10)
         ->  Bitmap Index Scan on tenk1_unique1  (cost=0.00..4.36 rows=10 width=0)
               Index Cond: (unique1 < 10)
   ->  Index Scan using tenk2_unique2 on tenk2 t2  (cost=0.29..7.90 rows=1 width=244)
         Index Cond: (unique2 = t1.unique2)
```

官方的成本公式：**Nested Loop 的成本 = 外侧扫描成本 + 外侧行数 × 内侧扫描成本 + 少量连接处理 CPU 成本**。

上例中：4.36（外侧）+ 10 × 7.90（内侧重复 10 次）+ 少量 CPU = 118.50。

**这解释了 Nested Loop 的胜负手：外侧行数。** 外侧 10 行，Nested Loop 很便宜；外侧 100 万行，同样的计划就是灾难。

### 3.3 Materialize：缓存内侧结果

```sql
EXPLAIN SELECT *
FROM tenk1 t1, tenk2 t2
WHERE t1.unique1 < 10 AND t2.unique2 < 10 AND t1.hundred < t2.hundred;

                                         QUERY PLAN
-------------------------------------------------------------------
 Nested Loop  (cost=4.65..49.36 rows=33 width=488)
   Join Filter: (t1.hundred < t2.hundred)
   ->  Bitmap Heap Scan on tenk1 t1  (cost=4.36..39.38 rows=10 width=244)
         Recheck Cond: (unique1 < 10)
         ->  Bitmap Index Scan on tenk1_unique1  (cost=0.00..4.36 rows=10 width=0)
               Index Cond: (unique1 < 10)
   ->  Materialize  (cost=0.29..8.51 rows=10 width=244)
         ->  Index Scan using tenk2_unique2 on tenk2 t2  (cost=0.29..8.46 rows=10 width=244)
               Index Cond: (unique2 < 10)
```

`Materialize` 节点的意思是：**内侧只扫描一次，把结果缓存在内存里，后续每次需要时直接从内存返回**。这对「内侧被反复读取」的场景是明确的优化。

### 3.4 Join Filter 与 Filter

外连接的计划里可能同时出现 `Join Filter` 和普通 `Filter`：

- **`Join Filter`** 来自外连接的 `ON` 子句。一行没通过 Join Filter，**仍然可能以 null-extended 的形式被输出**；
- **普通 `Filter`** 在外连接规则生效**之后**应用，是无条件地删除行。

**在内连接里，这两类过滤没有语义区别。** 但在外连接里看错会导致「行数怎么比我预期多」的困惑。

### 3.5 同一批数据，不同估算，不同连接算法

```sql
EXPLAIN SELECT *
FROM tenk1 t1, tenk2 t2
WHERE t1.unique1 < 100 AND t1.unique2 = t2.unique2;

                                        QUERY PLAN
-------------------------------------------------------------------
 Hash Join  (cost=226.23..709.73 rows=100 width=488)
   Hash Cond: (t2.unique2 = t1.unique2)
   ->  Seq Scan on tenk2 t2  (cost=0.00..445.00 rows=10000 width=244)
   ->  Hash  (cost=224.98..224.98 rows=100 width=244)
         ->  Bitmap Heap Scan on tenk1 t1  (cost=5.06..224.98 rows=100 width=244)
               Recheck Cond: (unique1 < 100)
               ->  Bitmap Index Scan on tenk1_unique1  (cost=0.00..5.04 rows=100 width=0)
                     Index Cond: (unique1 < 100)
```

对比 3.2 的 Nested Loop（外侧条件是 `unique1 < 10`），这里条件放宽到 `unique1 < 100`：

- 外侧行数从 10 涨到 100，Nested Loop 的成本变成 4.36 + 100 × 7.90 ≈ 794，超过 Hash Join 的 709.73；
- 于是优化器改用 Hash Join：**把一侧灌进内存哈希表，另一侧逐行探测**。

注意 `Hash` 节点在计划树里是 `Hash Join` 的子节点——它构建哈希表，是连接的输入。

### 3.6 Merge Join 与「排序比索引便宜」

```sql
EXPLAIN SELECT *
FROM tenk1 t1, onek t2
WHERE t1.unique1 < 100 AND t1.unique2 = t2.unique2;

                                        QUERY PLAN
-------------------------------------------------------------------
 Merge Join  (cost=0.56..233.49 rows=10 width=488)
   Merge Cond: (t1.unique2 = t2.unique2)
   ->  Index Scan using tenk1_unique2 on tenk1 t1  (cost=0.29..643.28 rows=100 width=244)
         Filter: (unique1 < 100)
   ->  Index Scan using onek_unique2 on onek t2  (cost=0.28..166.28 rows=1000 width=244)
```

Merge Join 要求输入按连接键有序。这里两侧都用索引扫描来获得顺序。

官方指出了一句很关键的话：**「顺序扫描加排序在排很多行时经常比索引扫描更划算，因为索引扫描需要非顺序的磁盘访问。」**

这一点很多人直觉是反的——「有索引就一定比全表扫描快」。对少量行不成立，对海量行更是反的。

### 3.7 用 enable/disable 开关做对照实验

优化器提供了一组开关，可以强制禁用某类计划：

```sql
SET enable_mergejoin = off;

EXPLAIN SELECT *
FROM tenk1 t1, onek t2
WHERE t1.unique1 < 100 AND t1.unique2 = t2.unique2;
```

官方称它为「粗糙的工具，但有用」。上面这个例子里，强制关闭 merge join 后优化器选了 Hash Join，成本 344.08 对比 Merge Join 的 233.49——**这就是优化器心里那笔账的差额**。

这些开关在排查时非常有用：如果 `enable_seqscan = off` 之后计划好了很多，说明问题在**优化器的估算**而不是「索引不够好」。

## 四、索引设计：别只背「最左前缀」

### 4.1 左前缀规则到底说了什么

PostgreSQL 官方对 B-tree 多列索引的表述是：

> 等值约束在前导列上，加上**第一个没有等值约束的列**上的任何不等约束，将始终用于限定索引中被扫描的部分。这些列右侧的约束会在索引内检查，因此总能省下访问表本身的次数，但它们**不必然减少**必须扫描的索引部分。

用一个更直白的话概括：

```
索引 (a, b, c)
可用的场景：
  a = 1                       ✅ 用 a 限定范围
  a = 1 AND b = 2             ✅ 用 a+b 限定范围
  a = 1 AND b > 2            ✅ 用 a+b 限定范围
  a = 1 AND b = 2 AND c = 3   ✅ 全都用上
  a = 1 AND c = 3             ⚠️  c 在索引内检查，但不减少扫描范围
  b = 2                       ❌ 无法用 b 限定范围（除非 skip scan 生效）
  c = 3                       ❌ 同上
```

### 4.2 skip scan：左前缀规则的例外

PostgreSQL 有 **skip scan** 优化，可以让缺少前导列等值约束的场景也能用上索引。

官方例子：索引 `(x, y)`，查询 `WHERE y = 7700`。

优化器的判断逻辑是：如果对每一个可能的 `x` 值都做一次 `x = N AND y = 7700` 的索引搜索，比其他任何可用方案都快，就采用这个策略。**这通常只在 `x` 的不同取值很少时才会发生**——因为只有这样，优化器才认为大部分索引叶页都不可能包含相关元组，跳过它们是划算的。

**如果 `x` 的不同取值很多，整个索引都得扫一遍，那时优化器宁可顺序扫描。**

这个机制在 `EXPLAIN ANALYZE` 里是看得见的：

```sql
EXPLAIN ANALYZE SELECT four, unique1 FROM tenk1 WHERE four BETWEEN 1 AND 3 AND unique1 = 42;

                                                              QUERY PLAN
-------------------------------------------------------------------
 Index Only Scan using tenk1_four_unique1_idx on tenk1  (cost=0.29..6.90 rows=1 width=8) (actual time=0.006..0.007 rows=1.00 loops=1)
   Index Cond: ((four >= 1) AND (four <= 3) AND (unique1 = 42))
   Heap Fetches: 0
   Index Searches: 3
```

`Index Searches: 3` —— 3 次搜索分别是 `four = 1 AND unique1 = 42`、`four = 2 AND unique1 = 42`、`four = 3 AND unique1 = 42`。因为 `four` 只有 4 个不同值，skip scan 适用。

**注意 `Heap Fetches: 0`** —— 这是 Index Only Scan 的标志，意味着所有需要的列都在索引里，一次回表都没发生。

### 4.3 索引列数上限与「三列原则」

官方说：

> 多列索引应当谨慎使用。在大多数情况下，单列索引就足够，且节省空间和时间。**超过三列的索引通常不会有帮助**，除非表的使用方式极其固定。

另外：索引最多 32 列（含 `INCLUDE` 列），这个限制可以在编译 PostgreSQL 时通过 `pg_config_manual.h` 修改。

不同索引类型的列顺序语义完全不同：

| 索引类型 | 列顺序的影响 |
| --- | --- |
| **B-tree** | 强左前缀依赖 |
| **GiST** | 首列不同取值少时，多列索引基本无效 |
| **GIN** | **与列顺序无关**，任意列组合的搜索效果相同 |
| **BRIN** | 与 GIN 一样与顺序无关；多个 BRIN 的唯一理由是要不同的 `pages_per_range` |

**「列顺序决定一切」只对 B-tree 成立。** 把 B-tree 的经验套到 GIN 上会做出错误的设计。

### 4.4 覆盖索引：把回表成本降到零

覆盖索引 = 索引里包含查询所需的**全部**列，查询根本不需要回表。

PostgreSQL 的做法是 `INCLUDE`：

```sql
CREATE INDEX idx_orders ON orders (customer_id) INCLUDE (amount, created_at);
```

`INCLUDE` 列不参与排序，只作为载荷存在。

SQLite 官方文档给出的对比很直观：

```
CREATE INDEX Idx3 ON FruitsForSale(fruit, state);          -- 双列索引
CREATE INDEX Idx4 ON FruitsForSale(fruit, state, price);    -- 覆盖索引
```

对 `SELECT price FROM fruitsforsale WHERE fruit='Orange' AND state='CA'`：

- 用 Idx3：一次二分找 rowid，再一次二分回表找 price —— **2 次二分**；
- 用 Idx4：一次二分在索引里直接拿到 price —— **1 次二分**。

但 SQLite 官方对这个提升的定性非常克制：

> 这是一个**常数因子**的性能提升（大致是速度翻倍）。但另一方面，它也只是一个改进：两倍的性能提升，远不如首次建索引时看到的那一百万倍提升那么显著。而且对大多数查询来说，1 微秒和 2 微秒的区别是察觉不到的。

**这是全文最需要校准预期的一句话：覆盖索引的收益是常数因子，不是数量级。** 而 PostgreSQL 里的 `Index Only Scan` 还要额外满足可见性映射（visibility map）条件才能真正免回表，`Heap Fetches: 0` 才是最终确认。

### 4.5 别留前缀重复的索引

SQLite 官方给了一条非常实用的规则：

> 一个好的经验法则是：**你的数据库 schema 里不应该同时存在两个索引，其中一个是另一个的前缀。删掉列数少的那个。** SQLite 仍然能用更长的索引做高效查找。

因为 `(fruit, state)` 能完全替代 `(fruit)`，多出来的 `state` 列只是让索引更大。**保留 `(fruit, state)`，删掉 `(fruit)`。**

这个规则在 PostgreSQL 里同样成立，但要小心：**删除短索引前要确认没有查询只依赖它**（比如依赖索引顺序的 `ORDER BY` 恰好只需要第一列——不过 `(fruit, state)` 同样能提供 `fruit` 的顺序）。

### 4.6 索引与排序的配合

SQLite 官方把「搜索 + 排序」分成了三种情况，这套框架非常清晰：

**情况一：单列索引 + ORDER BY**

```sql
SELECT * FROM fruitsforsale ORDER BY fruit;
```

用索引扫描，**排序步骤被消除**（`ORDER BY` 变成 no-op）。

但 SQLite 官方同时给出了一个反直觉的结论：

> 用索引排序的时间成本和不用索引排序是**一样的**。无索引排序 N 行需要 NlogN；用索引则要做 N 次 rowid 查找，每次 logN，总时间同样是 NlogN。

所以：

> 一般来说，索引排序**仍会被选中**，理由可能仅仅是因为它不需要先把整个结果集累积到临时存储再排序，因而**临时存储占用小得多**。

**所以「用索引排序避免排序」这个说法是错的**——它避免的是**临时存储**，不是排序本身的复杂度。只有**覆盖索引**才能真正把成本降为 N：

```sql
CREATE INDEX Idx4 ON FruitsForSale(fruit, state, price);
SELECT * FROM fruitsforsale ORDER BY fruit;
-- 覆盖索引：直接从索引一端走到另一端，成本 ∝ N，且不需要大缓冲区
```

**这是区分「排序成本」和「临时存储成本」的关键，也是很多优化建议说错的地方。**

**情况二：多列索引同时满足搜索与排序**

```sql
SELECT price FROM fruitforsale WHERE fruit='Orange' ORDER BY state;
```

用 `Idx3(fruit, state)`：一次二分找到 `fruit='Orange'` 的连续区间（因为 `fruit` 是最左列，所有这样的行必然相邻），然后从上往下扫，**输出天然按 `state` 排序**，ORDER BY 再次成为 no-op。

**这正是「索引列顺序 = 等值约束列在前、排序列紧随其后」这个设计口诀的原理。**

**情况三：部分排序（block sorting）**

```sql
SELECT * FROM fruitforsale ORDER BY fruit, price;
```

覆盖索引能保证 `fruit` 有序，但同一 `fruit` 内部 `price` 可能乱序。此时 SQLite **不做一次大排序，而是按每个不同的 `fruit` 值做一次小排序**。

官方列出的五个好处：

1. 多个小排序总体消耗的 CPU 周期少于一次大排序；
2. 每个小排序独立运行，任一时刻需要保留的临时存储信息少得多；
3. 已经由索引保证顺序的 ORDER BY 列可以从排序键中剔除，进一步降低存储需求和 CPU 时间；
4. 每个小排序一完成就能把结果行返回给应用，远早于全表扫描结束；
5. 存在 `LIMIT` 时，可能不必扫完整张表。

**「SQLite 总是尝试用索引做部分排序，即使完整索引排序不可能」** ——这是 SQLite 的默认策略。

### 4.7 OR 条件：OR-by-UNION

多列索引只对 AND 连接的约束有效。SQLite 官方对 OR 的处理是 OR-by-UNION：

```sql
SELECT price FROM FruitsForSale WHERE fruit='Orange' OR state='CA';
```

引擎分别处理每个 OR 分支，各自用索引找出 rowid，然后取并集。

**关键前提：OR-by-UNION 要有用，每个 OR 分支都必须有索引支撑。** 官方说得很直接：如果只有一个分支没索引，为了找它的 rowid 就得全表扫描，那还不如直接在原表上全表扫一遍拿全部结果。

PostgreSQL 的对应机制是 `BitmapOr`（对应 SQLite 的 OR-by-UNION）与 `BitmapAnd`（对应 AND-by-INTERSECT）。

顺带说一个有意思的差异：**SQLite 官方明确表示不实现 AND-by-INTERSECT**，理由是「相比只用单个索引，性能提升很小」。PostgreSQL 实现了 `BitmapAnd`。

## 五、统计信息：优化器的世界观

### 5.1 统计信息决定了所有决策

回到开头的论断：**优化器是基于估算行数做决策的。** 而估算的数据源就是统计信息。

PostgreSQL 的统计信息分两个部分。

### 5.2 表级统计：pg_class.reltuples / relpages

```sql
SELECT relname, relkind, reltuples, relpages
FROM pg_class
WHERE relname LIKE 'tenk1%';

       relname        | relkind | reltuples | relpages
----------------------+---------+-----------+-----------
 tenk1                | r       |     10000 |      345
 tenk1_hundred        | i       |     10000 |       11
 tenk1_thous_tenthous | i       |     10000 |       30
 tenk1_unique1        | i       |     10000 |       30
 tenk1_unique2        | i       |     10000 |       30
```

注意索引的 `relpages` 远小于表——索引紧凑得多。

**关键机制**：这两个值**不是实时更新的**，通常略微过期。它们由 `VACUUM`、`ANALYZE` 以及少数 DDL 命令（如 `CREATE INDEX`）更新。执行**没有扫全表**的 `VACUUM`/`ANALYZE` 时，会按扫描到的部分增量更新，所以是近似值。

而且——**优化器会按当前的物理表大小对 `pg_class` 里的值做缩放**，以得到更接近现实的近似。

### 5.3 列级统计：pg_statistic 与 pg_stats

`pg_statistic` 存的是选择率（selectivity）估算所需的信息，由 `ANALYZE` 和 `VACUUM ANALYZE` 更新，**即使刚更新也是近似的**。

但官方建议**不要直接读 `pg_statistic`**，而是用视图 `pg_stats`：

| | `pg_stats` | `pg_statistic` |
| --- | --- | --- |
| 可读性 | **所有用户可读** | 仅 superuser |
| 内容 | 只显示当前用户有权限读取的表的行 | 全量 |
| 格式 | 人类可读 | 系统表原始格式 |

用 `pg_stats` 看一列的分布：

```sql
SELECT attname, inherited, n_distinct,
       array_to_string(most_common_vals, E'\n') as most_common_vals
FROM pg_stats
WHERE tablename = 'road';
```

| attname | inherited | n_distinct | most_common_vals |
| --- | --- | --- | --- |
| name | f | -0.5681108 | I- 580 Ramp, I- 880 Ramp, Sp Railroad, ... |
| name | t | -0.5125 | I- 580 Ramp, I- 880 Ramp, ... |
| thepath | f | 0 | （空） |
| thepath | t | 0 | （空） |

两个要点：

1. **`n_distinct` 为负数**表示该列的不同值数量是总行数的某个比例（`-1` 表示所有值都不同，`-0.5` 表示约一半不同），正数则是绝对值；
2. **同一个列会出现两行**，`inherited=t` 是完整继承层次（包含子表）的统计，`inherited=f` 只算表本身。

### 5.4 statistics target：采样多少

`ANALYZE` 存进 `pg_statistic` 的信息量（尤其是 `most_common_vals` 和 `histogram_bounds` 数组的最大长度）可以按列调整：

```sql
ALTER TABLE t ALTER COLUMN c SET STATISTICS 500;
```

全局默认值是 `default_statistics_target`，**官方说目前的默认限制是 100 条**。

官方的取舍说明很清楚：

> 提高限制可能让规划器估算更准确，**特别是对数据分布不规则的列**，代价是占用更多 `pg_statistic` 空间、计算估算时稍微多点时间。反过来，对于数据分布简单的列，更低的限制可能就够了。

**这是数据分布驱动列的调优入口。**

### 5.5 扩展统计：当列之间相关时

官方对问题的描述：

> 常见的情况是慢查询跑出糟糕的执行计划，因为查询条件里用到的多个列是**相关的**。规划器通常假设多个条件彼此独立，而这个假设在列值相关时不成立。

而普通统计信息因为是**按单个列**采集的，**无法捕捉任何跨列相关性的知识**。

PostgreSQL 的解法是**扩展统计对象**（extended statistics / statistics objects）：

```sql
CREATE STATISTICS stts (dependencies) ON city, zip FROM zipcodes;
ANALYZE zipcodes;
```

创建对象本身只是登记了「我对这些列的组合感兴趣」，**真正的数据采集由 `ANALYZE`（手动或后台 auto-analyze）完成**。

三种类型：

| 类型 | 解决什么问题 |
| --- | --- |
| `dependencies` | 函数依赖：列 A 能否唯一决定列 B |
| `ndistinct` | 多列组合的不同值数量（用于 GROUP BY 估算） |
| `mcv` | 多列组合的最常见值列表 |

### 5.6 函数依赖（dependencies）

官方给的例子：

```sql
CREATE STATISTICS stts (dependencies) ON city, zip FROM zipcodes;
ANALYZE zipcodes;

SELECT stxkeys AS k, jsonb_pretty(stxddependencies::text::jsonb) AS dep
  FROM pg_statistic_ext JOIN pg_statistic_ext_data ON (oid = stxoid)
  WHERE stxname = 'stts';

 k   | 1 5
 dep | [{ "degree": 1.000000, "attributes": [1], "dependency": 5 },
       |   { "degree": 0.423130, "attributes": [5], "dependency": 1 }]
```

读法：

- **第 1 列（zip）完全决定第 5 列（city），系数 1.0**；
- **city 只在约 42% 的情况下决定 zip**——说明有 58% 的城市对应多个邮编。

对估算的影响：官方说「当查询涉及函数依赖列时，规划器会用依赖系数调整每个条件的选择率估算，以避免产生低估」。

**换句话说：没有这个统计信息时，优化器把 `city = 'X' AND zip = 'Y'` 当成两个独立条件，选择率相乘——结果就是低估。**

**函数依赖的三个限制（官方明确列出）**：

1. **只对「列 vs 常量」的简单等值条件、以及常量 `IN` 子句生效**。列与列比较、列与表达式比较、范围条件、`LIKE` 一律不适用；
2. **假设条件之间是相容的、也就是冗余的**。对于
   ```sql
   SELECT * FROM zipcodes WHERE city = 'San Francisco' AND zip = '94105';
   ```
   规划器忽略 `city` 条件对选择率的影响，这是对的。但对于
   ```sql
   SELECT * FROM zipcodes WHERE city = 'San Francisco' AND zip = '90210';
   ```
   实际上**一行都不匹配**，优化器却依然按冗余处理——因为函数依赖统计信息不足以得出「结果为空」的结论。

3. 官方给的务实的建议：**如果应用层已经保证只允许选相容的城市和邮编组合（比如 GUI 里联动），这个假设通常成立；否则函数依赖可能不是可行的选项。**

**这就是扩展统计的边界：它修正的是「估算偏差」，不是「语义正确性」。**

### 5.7 ndistinct：多列的不同值数量

```sql
CREATE STATISTICS stts2 (ndistinct) ON city, state, zip FROM zipcodes;
ANALYZE zipcodes;
```

结果：

| 组合 | ndistinct |
| --- | --- |
| (city, state) | 33178 |
| (city, zip) | 33178 |
| (state, zip) | 33178 |
| (city, state, zip) | 33178 |

前三者相同是预期的——因为在这张表里 zip 本身唯一。

而 **(city, state) 只有 27435** 个不同组合，比单看列估算的要少。**这个差异就是 GROUP BY 估算出错、优化器选错计划的来源。**

官方的建议很克制：**只为真正用于分组、且分组数估算失准导致坏计划的列组合创建 `ndistinct` 统计对象**，否则 `ANALYZE` 周期就是白费。

### 5.8 mcv：多列最常见值组合

```sql
CREATE STATISTICS stts3 (mcv) ON city, state FROM zipcodes;
ANALYZE zipcodes;

SELECT m.* FROM pg_statistic_ext join pg_statistic_ext_data on (oid = stxoid),
                pg_mcv_list_items(stxdmcv) m WHERE stxname = 'stts3';

 index |         values         | nulls | frequency | base_frequency
-------+------------------------+-------+-----------+----------------
     0 | {Washington, DC}       | {f,f} |  0.003467 |        2.7e-05
     1 | {Apo, AE}              | {f,f} |  0.003067 |        1.9e-05
     2 | {Houston, TX}          | {f,f} |  0.002167 |       0.000133
     3 | {El Paso, TX}          | {f,f} |     0.002 |       0.000113
     4 | {New York, NY}         | {f,f} |  0.001967 |       0.000114
```

**这是全文最戏剧性的一组数字。** 官方解读：

> 最常见的 (city, state) 组合是华盛顿特区，样本中的实际频率约为 **0.35%**。而该组合的基础频率（按各列简单频率算出来）只有 **0.0027%**，导致**两个数量级的低估**。

基础频率是怎么来的？按两列各自的边缘分布独立相乘。但实际数据里，「Washington, DC」这个组合出现的概率比独立假设高两个数量级。

**两个数量级的低估，意味着优化器对「`city='Washington, DC' AND state='DC'`」这个查询的行数估算会差 100 倍以上。** 对 Nested Loop 来说，外侧行数直接乘进成本，100 倍的误差就是灾难。

与前两者一样，官方的建议是：**只为真正一起使用的条件组合、且确实因为低估而产生了坏计划的列创建。**

### 5.9 扩展统计的采样成本

官方明确说明：`ANALYZE` 计算扩展统计时，**用的是它为单列统计采集的同一份表行样本**。

所以：

> 通过提高表或列的 statistics target 来增大样本量，通常也会让扩展统计更准确，代价是计算它们花的时间也更多。

**这意味着「扩展统计不准确」有时可以通过提高 statistics target 解决，而不必新建统计对象。**

### 5.10 什么时候需要手动 ANALYZE

PostgreSQL 的 `EXPLAIN` 文档里有一段说明：

> 为了让查询规划器做出合理决策，**所有查询涉及的表的 `pg_statistic` 数据都应该是最新的**。通常 [autovacuum 守护进程](https://www.postgresql.org/docs/current/routine-vacuuming.html#AUTOVACUUM)会自动处理这件事。**但是如果表的内容最近有大量变化，你可能需要手动执行 `ANALYZE`，而不是等 autovacuum 来追上这些变化。**

所以什么时候要手动 `ANALYZE`：

- 表刚做完大批量导入；
- autovacuum 阈值没到但数据分布已经变了（比如把 90% 的行都改成了同一个值）；
- autovacuum 被禁用或延迟了；
- 刚建完索引（官方说 `CREATE INDEX` 会更新 `pg_class`，但列级统计仍需 `ANALYZE`）。

### 5.11 ANALYZE 是随机的——所以估算会飘

官方在 EXPLAIN 文档里提醒：

> `ANALYZE` 命令使用**随机采样**来估算数据统计；因此，**即使表中数据的实际分布没有变化，一次新的 `ANALYZE` 之后成本估算也可能发生变化。**

Using EXPLAIN 文档里也重复了这一点：

> 估算只是近似的。如果你重复这个实验，可能会得到略有不同的估算；而且**每次 `ANALYZE` 之后它都可能改变**，因为 `ANALYZE` 产生的统计信息取自表的随机样本。

**工程含义：不要因为「重跑一次 ANALYZE 后计划变了」就认为数据库行为不稳定。** 这是正常现象，也是为什么生产上要用 `auto_explain` 或 `pg_stat_statements` 做长期观察而不是反复手动触发。

### 5.12 参数化查询：custom plan vs generic plan

当语句带 `$1` 占位符时，优化器有两种策略：

- **custom plan**：按实际参数值生成计划，每次都用最贴合的估算；
- **generic plan**：不依赖参数值，参数较通用时避免反复重新规划的开销。

`EXPLAIN` 文档给的对比很直接：

```sql
PREPARE query(int, int) AS SELECT sum(bar) FROM test
    WHERE id > $1 AND id < $2
    GROUP BY foo;

EXPLAIN ANALYZE EXECUTE query(100, 200);
-- Index Cond: ((id > 100) AND (id < 200))
-- Index Searches: 1

EXPLAIN (GENERIC_PLAN)
  SELECT sum(bar) FROM test
    WHERE id > $1 AND id < $2
    GROUP BY foo;
-- Index Cond: ((id > $1) AND (id < $2))
```

**custom plan 的估算基于真实参数值（id 范围 100-200，估计 99 行），generic plan 只能基于列的总体分布（估计 500 行）。**

`GENERIC_PLAN` 选项不能和 `ANALYZE` 同时使用。它的价值在于：**当一条参数化查询在生产中出现「计划突然翻转」时，可以用它对比 custom 与 generic 的估算差异。**

**一个实用的诊断手法**：如果 generic plan 的估算与 custom plan 差距巨大，说明优化器的行数估算在某类参数值上系统性偏差——这往往指向统计信息缺失或数据倾斜。

## 六、排查清单：从观测到修复

### 6.1 标准排查流程

```
1. 找到慢 SQL（pg_stat_statements / APM / 慢查询日志）
2. EXPLAIN（不带 ANALYZE）先看计划形态 —— 这一步是安全的
3. EXPLAIN (ANALYZE, BUFFERS) 在可回滚事务里看真实数据
4. 对比估算行数 vs 实际行数 —— 差一个数量级就是估算问题
5. 估算对了但仍然慢 → 是访问模式/IO 问题，看 Buffers
6. 估算错了 → 查统计信息，而不是急着加索引
7. 修复后重新 EXPLAIN 验证，并对比真实耗时
```

**第 2 步和第 3 步要分开**：先看不执行的计划，因为 `EXPLAIN ANALYZE` 会真的执行语句。

### 6.2 估算 vs 实际的判读表

| 现象 | 含义 | 处理方向 |
| --- | --- | --- |
| 估算 ≈ 实际，但慢 | 计划本身在该条件下就是最优的 | 换访问模式、减数据量、加覆盖索引 |
| 估算 << 实际 | 优化器严重低估，代价被低估 | 补统计信息 / 扩展统计 / 提高 statistics target |
| 估算 >> 实际 | 优化器高估，选了过于保守的计划 | 补统计信息，或检查索引选择性 |
| `rows` 差异巨大但在其他节点 | 真正的分歧点在这层 | 沿树往下找第一个偏离的节点 |
| BitmapAnd/BitmapOr 的 rows=0 | 实现限制 | 忽略，看父节点 |

**找「第一个偏离点」是核心技巧**：一棵计划树里，第一个估算出错的节点就是问题源头；它下面的节点都是被这个错误估算带偏的。

### 6.3 索引设计的工程清单

| 检查项 | 判定 | 说明 |
| --- | --- | --- |
| 索引覆盖了实际的 WHERE 列 | 是 | 避免 `Filter` 而不是 `Index Cond` |
| 索引列顺序匹配等值约束在前 | 是 | B-tree 左前缀规则 |
| 排序列紧跟等值约束列 | 是 | 让 ORDER BY 变成 no-op |
| 没有前缀重复的索引 | 是 | 删掉列数少的那个 |
| 多列索引不超过三列 | 是 | 官方建议 |
| 覆盖索引用上了 | 检查 `Heap Fetches: 0` | Index Only Scan 才算生效 |
| 没有为低基数首列建 GiST 多列索引 | 是 | 首列不同值少则多列索引无效 |
| GIN 索引不纠结列顺序 | 是 | GIN 与列顺序无关 |
| 索引的写入代价可接受 | 是 | 每个索引都会拖慢 INSERT/UPDATE |

### 6.4 统计信息的工程清单

| 检查项 | 判定 | 说明 |
| --- | --- | --- |
| `pg_statistic` 是最新的 | 是 | 大批量变更后手动 `ANALYZE` |
| autovacuum 正常 | 是 | 检查 `autovacuum` 相关设置与延迟 |
| 列的 `statistics target` 合适 | 是 | 分布不规则的列调高 |
| 相关列已建扩展统计 | 视情况 | 仅在确有坏计划时创建 |
| 扩展统计类型选对了 | 是 | 函数依赖 / ndistinct / mcv 各有适用面 |
| 估算与实际的差距 | < 一个数量级 | 超过就是问题 |

### 6.5 一些常见的错误认知

| 说法 | 事实 |
| --- | --- |
| 「cost=445 就是 445 毫秒」 | 错。cost 是任意单位，惯例上等于磁盘页读取次数 |
| 「rows 是扫描的行数」 | 错。rows 是输出行数，扫描行数要看 `Rows Removed by Filter` |
| 「EXPLAIN ANALYZE 只是看看计划」 | 错。它会真的执行语句，副作用照常发生 |
| 「建了索引就一定用得上」 | 错。估算错了照样走顺序扫描 |
| 「有索引就一定比全表扫描快」 | 错。大量行时顺序扫描+排序可能更便宜 |
| 「覆盖索引能带来数量级提升」 | 错。是常数因子（大致翻倍） |
| 「用索引排序比全表排序快」 | 错。总时间都是 NlogN，省的是临时存储 |
| 「ANALYZE 之后计划变了说明不稳定」 | 错。ANALYZE 用随机采样，估算本就会飘 |
| 「函数依赖统计能保证结果正确」 | 错。它只修正估算，不改变语义 |
| 「Filter 减少了扫描量」 | 错。Filter 只减少输出行数，成本通常还上升 |

## 小结

1. **慢查询的本质是估算与现实脱节。** 优化器基于估算行数决策，估算错了决策必然错。优化查询就是让估算贴近现实。
2. **执行计划是一棵树。** 缩进表示层级，父节点 cost 包含子节点。找到**第一个估算偏离的节点**，就是问题源头。
3. **cost 的四个数字**：启动成本 / 总成本 / 输出行数 / 平均行宽。cost 单位是页读取次数，不是毫秒。
4. **`Index Cond` vs `Filter` 是核心分界。** Filter 只减输出行数不减扫描量，成本通常还上升。索引要覆盖 WHERE 列才能变成 `Index Cond`。
5. **`Seq Scan` / `Index Scan` / `Bitmap Heap Scan` 的选择**取决于命中行数：行少用 Index Scan，行多且分散用 Bitmap，命中很多用 Seq Scan。
6. **`LIMIT` 会改变计划**，因为它改变成本模型的插值方式。位图扫描躲不掉启动成本，小结果集下索引扫描更划算。
7. **连接算法看外侧行数。** Nested Loop 成本 = 外侧成本 + 外侧行数 × 内侧成本；行数涨上去就会切换到 Hash Join。
8. **Merge Join 需要有序输入**，而顺序扫描+排序在大量行时可能比索引扫描便宜——「有索引一定更快」是错的。
9. **B-tree 索引有左前缀规则，但 skip scan 是例外**（前导列不同取值少时生效）。GIN 与列顺序无关，GiST 首列取值少则多列索引无效。官方建议多列索引不超过三列。
10. **覆盖索引是常数因子提升，不是数量级。** 它省掉的是回表；而「用索引排序」省的是临时存储，两者是不同的成本。
11. **不要留前缀重复的索引**，长的能完全替代短的。
12. **统计信息分两层**：`pg_class.reltuples/relpages`（表级，随物理大小缩放）和 `pg_statistic`/`pg_stats`（列级，普通用户读 `pg_stats`）。
13. **扩展统计解决跨列相关性**：`dependencies`（函数依赖）、`ndistinct`（分组基数）、`mcv`（组合最常见值）。mcv 例子里的两个数量级低估，是估算失真的极端样本。
14. **扩展统计只修正估算，不改语义。** 函数依赖假设条件相容，对「结果应为 0」的查询无能为力。
15. **ANALYZE 是随机采样**，所以每次跑完估算都可能变；不要把「计划漂移」误判为系统不稳定。generic plan 与 custom plan 的对比，是诊断参数化查询估算偏差的好工具。
16. **排查顺序**：先 `EXPLAIN`（安全）→ 再 `EXPLAIN (ANALYZE, BUFFERS)`（会执行，写操作必须包事务）→ 找第一个偏离点 → 修统计信息或索引 → 重新验证。

## 参考资料

- PostgreSQL 19 官方文档：[EXPLAIN](https://www.postgresql.org/docs/current/sql-explain.html)
- PostgreSQL 19 官方文档：[14.1 Using EXPLAIN](https://www.postgresql.org/docs/current/using-explain.html)
- PostgreSQL 19 官方文档：[14.2 Statistics Used by the Planner](https://www.postgresql.org/docs/current/planner-stats.html)
- PostgreSQL 19 官方文档：[11.3 Multicolumn Indexes](https://www.postgresql.org/docs/current/indexes-multicolumn.html)
- PostgreSQL 19 官方文档：[ANALYZE](https://www.postgresql.org/docs/current/sql-analyze.html)
- PostgreSQL 19 官方文档：[Autovacuum Daemon](https://www.postgresql.org/docs/current/routine-vacuuming.html#AUTOVACUUM)
- PostgreSQL 19 官方文档：[Planner Cost Constants](https://www.postgresql.org/docs/current/runtime-config-query.html#RUNTIME-CONFIG-QUERY-CONSTANTS)
- SQLite 官方文档：[Query Planning](https://sqlite.org/queryplanner.html)
- SQLite 官方文档：[WITHOUT ROWID](https://sqlite.org/withoutrowid.html)

