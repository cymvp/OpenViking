# OpenViking 检索与记忆架构分析

## 一、检索阶段的完整详细流程

整个检索过程分 5 步，从用户查询到返回结果。

### Step 0: 上下文准备（Session 层）

**入口**: `session.get_context_for_search()` → `openviking/session/session.py:658`

```
输入: 用户的 query
输出: { latest_archive_overview, current_messages[-20:] }
```

从会话中提取两样东西：最近 20 条消息 + 最新已完成归档的 `.overview.md` 摘要。这是后续意图分析的输入。

不会把所有历史消息都塞进上下文，而是用"最近消息 + 历史压缩摘要"组合。

---

### Step 1: 意图分析（有会话上下文时才触发）

**入口**: `VikingFS.search()` → `openviking/storage/viking_fs.py:988`

```python
# 只在有会话上下文时才走意图分析
if session_summary or current_messages:
    analyzer = IntentAnalyzer(max_recent_messages=5)
    query_plan = await analyzer.analyze(
        compression_summary=session_summary,
        messages=current_messages,      # 只取最近 5 条
        current_message=query,
        context_type=target_context_type,
        target_abstract=target_abstract,
    )
    typed_queries = query_plan.queries   # 多个 TypedQuery
else:
    # 无会话上下文：直接构造 query，按 MEMORY/RESOURCE/SKILL 各一个
    typed_queries = [TypedQuery(query=query, context_type=ct) for ct in all_types]
```

LLM 分析后生成多个 `TypedQuery`，每个包含：
- `query`（改写后的查询）
- `context_type`（MEMORY / RESOURCE / SKILL）
- `priority`
- `intent`

**意图分析器**: `openviking/retrieve/intent_analyzer.py`
- 输入上下文: 压缩摘要（最多 30000 字符）+ 最近 5 条消息 + 当前查询
- 调用 LLM 生成多个 TypedQuery
- 每个 query 可以针对不同类型的上下文（记忆/资源/技能）

---

### Step 2: 并发执行多个 TypedQuery

```python
# viking_fs.py:1051 — 所有 TypedQuery 并发执行
query_results = await asyncio.gather(*[_execute(tq) for tq in typed_queries])
```

每个 TypedQuery 独立调用一次 `HierarchicalRetriever.retrieve()`。

---

### Step 3: 单次 retrieve() 内部的检索流程

这是核心。在 `openviking/retrieve/hierarchical_retriever.py:87` 中：

#### 3a. 确定根目录

**方法**: `_get_root_uris_for_type()` → `hierarchical_retriever.py:589`

```
如果指定了 target_directories → 直接用
否则按 context_type 确定:
  MEMORY   → ["viking://user/{user}/memories", "viking://agent/{agent}/memories"]
  RESOURCE → ["viking://resources"]
  SKILL    → ["viking://agent/{agent}/skills"]
  None     → 以上全部
```

#### 3b. 全局向量搜索

**方法**: `_global_vector_search()` → `hierarchical_retriever.py:224`

```python
# 对整个租户的向量库做一次 top-k 搜索，不限 level
global_results = await vector_proxy.search_global_roots_in_tenant(
    query_vector=query_vector,
    context_type=context_type,
    limit=max(limit, 5),   # GLOBAL_SEARCH_TOPK = 5
)
```

全局搜索**不区分 L0/L1/L2**，对所有向量做 ANN 搜索。返回的结果被**分流**：

```python
# L2 结果 → 初始候选者（直接进入结果池）
initial_candidates = [r for r in global_results if r.get("level", 2) == 2]

# 非 L2 结果 → 起始点（用于递归搜索的入口）
# 在 _merge_starting_points 中明确排除 L2:
global_results = [r for r in global_results if r.get("level", 2) != 2]
```

#### 3c. 合并起始点

**方法**: `_merge_starting_points()` → `hierarchical_retriever.py:281`

```python
# 把全局搜索发现的 L0/L1 目录 + 预设根目录合并
# 如果有 rerank 模型且 mode=THINKING，先对起始点做 rerank
points = global_search_dirs(有分数) + root_uris(分数=0.0)
```

#### 3d. 递归搜索 — 核心循环

**方法**: `_recursive_search()` → `hierarchical_retriever.py:351`

```
优先队列 dir_queue: [(-score, uri)]   ← 按分数排序
已访问集合 visited: set()
候选结果 collected_by_uri: dict()     ← uri → 最高分记录

# 初始候选者（全局搜索命中的 L2）直接进入候选池
for r in initial_candidates:
    if r.level == 2:
        collected_by_uri[uri] = r

# 起始点进入优先队列
for uri, score in starting_points:
    heapq.heappush(dir_queue, (-score, uri))

while dir_queue 不为空:
    取出最高分的目录 current_uri

    ① 在该目录下搜索子节点（向量搜索 search_children_in_tenant）
    ② 如果 mode=THINKING 且有 rerank → 对子节点做 rerank
    ③ 对每个子节点:
       计算传播分数:
         final_score = 0.5 × child_score + 0.5 × parent_score
         (alpha = SCORE_PROPAGATION_ALPHA = 0.5)

       if final_score > threshold:
           if level != 2:  → 是目录(L0/L1) → 加入 dir_queue 继续探索
           else:           → 是文件(L2)    → 加入 collected_by_uri 候选池
           # 同一 URI 只保留最高分

    ④ 收敛检测: 如果 top-k 候选连续 3 轮不变 → 提前退出
       (MAX_CONVERGENCE_ROUNDS = 3)
```

**关键参数**:
- `SCORE_PROPAGATION_ALPHA = 0.5` — 子节点分数与父节点分数各占 50%
- `DIRECTORY_DOMINANCE_RATIO = 1.2` — 目录分数需超过最大子节点分数
- `MAX_CONVERGENCE_ROUNDS = 3` — 收敛判定轮数

#### 3e. 热度加权 + 最终排序

**方法**: `_convert_to_matched_contexts()` → `hierarchical_retriever.py:500`

```python
semantic_score = candidate._final_score
h_score = hotness_score(active_count, updated_at)  # 频率×时效衰减
final_score = 0.8 * semantic_score + 0.2 * h_score
# HOTNESS_ALPHA = 0.2
```

同时为每个候选项加载关联上下文（最多 5 个 relation）。

---

### Step 4: 聚合返回

所有 TypedQuery 的结果按 MEMORY / RESOURCE / SKILL 分类聚合成 `FindResult` 返回。

```python
find_result = FindResult(
    memories=memories,
    resources=resources,
    skills=skills,
    query_plan=query_plan,
    query_results=query_results,
)
```

---

## 二、全局向量检索 vs 递归检索的关系

```
┌──────────────────────────────────────────────────────────────┐
│                  全局向量搜索 (Step 3b)                       │
│  对整个向量库做一次 ANN top-k，不限 level                    │
│  目的: 发现"可能相关的入口点" + 直接命中的 L2 文件           │
│                                                                │
│  输出分流:                                                     │
│  ┌──────────────────┐    ┌──────────────────────────┐         │
│  │ L0/L1 命中       │    │ L2 命中                  │         │
│  │ → 起始点(有分数) │    │ → initial_candidates     │         │
│  └────────┬─────────┘    └───────────┬──────────────┘         │
│           │                          │                         │
│           ▼                          ▼                         │
│  ┌──────────────────────────────────────────────────┐         │
│  │           递归搜索 (Step 3d)                      │         │
│  │                                                    │         │
│  │  起始点 = 全局L0/L1 + 预设根目录(分数=0)          │         │
│  │  initial_candidates 直接进入候选池                 │         │
│  │                                                    │         │
│  │  优先队列循环:                                     │         │
│  │    取最高分目录 → 搜子节点 → rerank               │         │
│  │    ├── L0/L1 子节点 → 入队继续递归                │         │
│  │    └── L2 子节点   → 收集进候选池(终端节点)       │         │
│  │                                                    │         │
│  │  收敛: top-k 连续 3 轮不变 → 退出                 │         │
│  └──────────────────────────────────────────────────┘         │
│                          │                                     │
│                          ▼                                     │
│  ┌──────────────────────────────────────────────────┐         │
│  │  热度加权 + 最终排序                              │         │
│  │  final = 0.8 × semantic + 0.2 × hotness          │         │
│  │  返回 top-k 个 MatchedContext                     │         │
│  └──────────────────────────────────────────────────┘         │
└──────────────────────────────────────────────────────────────┘
```

### 关系总结

| 维度 | 全局向量搜索 | 递归搜索 |
|------|-------------|----------|
| 搜索范围 | 整个向量库 | 从起始点逐层深入 |
| Level 限制 | 无限制（L0/L1/L2 都搜） | L0/L1 递归，L2 只收集 |
| 作用 | 粗筛：快速定位相关入口 | 精搜：沿目录树结构化探索 |
| 分数来源 | ANN 向量相似度 | 向量相似度 + 父节点分数传播 |
| 执行次数 | 1 次 | 多轮（直到收敛或队列空） |

**互补关系**:
- 全局搜索可能直接命中一个深层的 L2 文件（跳过层级导航）
- 递归搜索则保证不遗漏与查询语义路径一致的内容
- 全局搜索为递归搜索提供高质量起始点，避免每次都从根目录开始

---

## 三、L2 内容的两条召回路径

### 路径 A: 被动命中（检索阶段）

1. **全局向量搜索直接命中**: L2 文件的 embedding 与 query 高度相似 → 直接进入 `initial_candidates`
2. **递归搜索中发现**: 探索某个 L0/L1 目录时，其下的 L2 子节点被向量搜索命中 → 加入候选池

两种情况下，返回的都是 `MatchedContext`（包含 uri、abstract、score），**不包含 L2 全文**。

### 路径 B: 主动读取（Agent 决策阶段）

Agent 拿到检索结果后，**自行决定**是否需要读取 L2 全文：

```python
# bot/vikingbot/agent/tools/ov_file.py:432
level = "read"  # 默认获取完整内容 (L2)
content = await client.read_content(uri, level=level)
```

对应 HTTP API:
```
GET /api/v1/content/read?uri=viking://...       → L2 完整内容
GET /api/v1/content/abstract?uri=viking://...   → L0 摘要
GET /api/v1/content/overview?uri=viking://...   → L1 概览
```

**设计哲学**: L0/L1 是"导航层"用于检索定位，L2 是"内容层"只在确认相关性后才加载全文，避免大量 token 浪费。

---

## 四、记忆的时间标记

### Context 对象自带时间戳

**定义**: `openviking/core/context.py:64-65`

```python
self.created_at = created_at or datetime.now(timezone.utc)
self.updated_at = updated_at or self.created_at
self.active_count = active_count  # 被访问次数
```

### 时间戳的用途

| 字段 | 更新时机 | 用途 |
|------|----------|------|
| `created_at` | 创建时 | 持久化到向量库 |
| `updated_at` | 每次被检索命中时（`update_activity()`） | 热度衰减计算 |
| `active_count` | 每次被检索命中时递增 | 频率评分 |

### 热度评分公式

**定义**: `openviking/retrieve/memory_lifecycle.py`

```python
# 频率分量
freq = sigmoid(log1p(active_count))

# 时效分量（7 天半衰期）
age_days = (now - updated_at).total_seconds() / 86400
decay_rate = ln(2) / 7.0
recency = exp(-decay_rate * age_days)

# 综合热度
hotness = freq × recency   # 范围 [0.0, 1.0]

# 最终检索分数
final_score = 0.8 × semantic_score + 0.2 × hotness_score
```

衰减示例:
- 1 天未访问 → recency ≈ 0.91
- 7 天未访问 → recency = 0.50
- 14 天未访问 → recency = 0.25
- 30 天未访问 → recency ≈ 0.05

---

## 五、短时记忆 vs 长时记忆的设计

OpenViking 用 **Session 层 vs User/Agent 层** 来区分，而非简单的时间窗口。

### Session 层 = "短时记忆"

```
viking://session/{session_id}/
  ├── messages.jsonl          ← 原始对话消息（完整保留）
  ├── .meta.json              ← 会话元数据
  └── history/
      ├── archive_000/        ← 第 1 次压缩归档
      │   ├── messages.jsonl  ← 原始消息备份
      │   ├── .abstract.md   ← L0 摘要
      │   ├── .overview.md   ← L1 概要
      │   └── .done          ← 完成标记
      ├── archive_001/        ← 第 2 次压缩归档
      └── ...
```

- **生命周期**: 单次会话
- **内容**: 原始对话消息
- **压缩机制**: 当消息积累到一定量，`commit_async()` 触发归档

### User/Agent 层 = "长时记忆"

```
viking://user/{user_space}/memories/
  ├── preferences/     ← 用户偏好（可合并更新）
  ├── entities/        ← 实体记忆（项目、人物、概念）
  └── events/          ← 事件记录（不可变）

viking://agent/{agent_space}/memories/
  ├── cases/           ← 具体案例（不可变）
  └── patterns/        ← 可复用模式（不可变）
```

- **生命周期**: 跨会话永久保存
- **来源**: 从 Session 压缩归档中由 LLM 提取

### 6 类记忆的更新策略

| 类别 | 归属 | 更新策略 | 说明 |
|------|------|----------|------|
| Profile | User | **始终合并**（跳过去重） | 用户画像 |
| Preferences | User | 去重 → CREATE/MERGE/DELETE | 偏好可以被更新覆盖 |
| Entities | User | 去重 → CREATE/MERGE/DELETE | 实体可以追加信息 |
| Events | User | 去重 → CREATE/SKIP | 事件不可变，只创建或跳过 |
| Cases | Agent | 去重 → CREATE/SKIP | Agent 案例不可变 |
| Patterns | Agent | 去重 → CREATE/SKIP | Agent 模式不可变 |

### 从短时到长时的转化过程

```
Session commit_async()  (openviking/session/session.py:349)
  │
  ├── Phase 1 (同步, PathLock 保护):
  │   ├── 复制消息到 messages_to_archive
  │   ├── 清空活跃消息列表
  │   ├── 递增 compression_index
  │   └── 写入 archive_N/messages.jsonl
  │
  └── Phase 2 (异步后台, asyncio.create_task):
      │
      ├── 获取上一次归档摘要 (latest_archive_overview)
      │
      ├── LLM 生成归档摘要
      │   ├── → archive_N/.abstract.md  (L0)
      │   └── → archive_N/.overview.md  (L1)
      │
      ├── SessionCompressor.extract_long_term_memories()
      │   │
      │   ├── MemoryExtractor.extract()
      │   │   └── LLM 从消息中提取 6 类候选记忆
      │   │
      │   ├── 对每个候选记忆:
      │   │   ├── Profile → 始终合并（跳过去重）
      │   │   ├── Tools/Skills → 特殊合并逻辑（按调用统计）
      │   │   └── 其他类别 → MemoryDeduplicator.deduplicate()
      │   │       ├── 向量相似度查重 + LLM 判断
      │   │       └── 决策: CREATE / MERGE / DELETE / SKIP
      │   │
      │   ├── 写入 viking://user/.../memories/ 或 viking://agent/.../memories/
      │   ├── 入队向量化 (embedding queue)
      │   └── 批量刷新语义操作 (semantic queue)
      │
      ├── 创建双向关联 (memory ↔ resource/skill)
      ├── 更新 active_count（被引用的上下文）
      ├── Redo log 标记完成
      └── 写 .done 标记（标记归档完成）
```

### 关键设计特点

1. **不是简单的时间窗口区分**: 不是"最近 N 天是短时，之前是长时"。而是 Session 消息通过 LLM 提取+去重后"晋升"为长期记忆。

2. **长期记忆有自然衰减**: 通过 `hotness_score` 的 7 天半衰期，不常访问的长期记忆在检索排序中自然降权，但**不会被删除**。

3. **会话恢复时两层都用到**: 最近消息（短时）+ 归档摘要（压缩的短时）用于意图分析；长期记忆通过向量检索被召回。

4. **去重是关键门控**: 同一信息不会在长期记忆中重复存储，`MemoryDeduplicator` 用向量相似度 + LLM 判断来决定 CREATE/MERGE/DELETE/SKIP。

5. **崩溃恢复**: Phase 2 通过 redo log 保护（`openviking/storage/transaction/redo_log.py`），进程崩溃后可以重放未完成的记忆提取。

---

## 六、关键源码文件索引

| 模块 | 文件路径 | 作用 |
|------|----------|------|
| 分层检索器 | `openviking/retrieve/hierarchical_retriever.py` | 全局搜索 + 递归搜索核心 |
| 意图分析 | `openviking/retrieve/intent_analyzer.py` | LLM 意图分析生成 TypedQuery |
| 热度评分 | `openviking/retrieve/memory_lifecycle.py` | 频率×时效衰减公式 |
| 会话管理 | `openviking/session/session.py` | 会话加载/提交/归档 |
| 记忆压缩器 | `openviking/session/compressor.py` | 6 类记忆提取 + 去重 |
| 记忆去重 | `openviking/session/memory_deduplicator.py` | 向量相似度 + LLM 去重判断 |
| 记忆提取 | `openviking/session/memory_extractor.py` | LLM 从消息提取候选记忆 |
| 虚拟文件系统 | `openviking/storage/viking_fs.py` | search/find 入口 |
| 上下文定义 | `openviking/core/context.py` | Context 对象（含时间戳） |
| 目录结构 | `openviking/core/directories.py` | 预设目录树定义 |
| 内容 API | `openviking/server/routers/content.py` | L0/L1/L2 HTTP 接口 |
| Bot 工具 | `bot/vikingbot/agent/tools/ov_file.py` | Agent 读取 L2 全文 |
