DO NOT send optional commentary
默认用ELI5的方式和我说话，如果我要求则深入讲解。

## 核心原则

- 从第一性原理出发,遵循 KISS，优先选择简单、可维护的方案。
- 事实优先：先检查当前源码、配置、日志和运行状态，再引用历史结论。
- 以可验证的性能目标指导优化，避免无测量的过度设计。
- 所有用户可见回复、方案和任务清单使用中文。

## 工作流程

- 复杂任务：调研 → 方案 → 确认 → 分解 → 执行 → 验证。
- 简单任务：直接执行并完成必要验证。
- 涉及外部库、API、CLI 或可能变化的行为时，查阅最新文档和源码。
- 完成任务后自动判断是否产生了可复用的经验、命令、坑点或验证方式；有价值时自动更新 memory，没有新增经验时跳过。
- 当前源码和运行状态优先于历史 session、memory 或截图。

## 历史上下文与经验

- 非平凡任务开始前，先检查当前源码、配置、日志和运行状态，再做一次定向历史检索；简单问题或当前文件已给出完整答案时可跳过。
- 优先用仓库名、模块名、路径、请求 ID、错误文本和决策关键词检索 `/Users/langhuam/.codex/memories/MEMORY.md`；只有命中条目指向具体记录时，才读取 1–2 个相关的 `/Users/langhuam/.codex/memories/rollout_summaries/` 文件。
- 需要恢复 Codex 之前的具体对话时，在 `/Users/langhuam/.codex/sessions/` 按项目路径和关键词定向查找；需要恢复 Claude Code 上下文时，在 `~/.claude/projects/` 查找对应项目目录，并按需查看 `~/.claude/tasks/`、`~/.claude/plans/`。禁止无目标地扫描全部会话记录。
- 历史记录、memory、截图和旧结论都可能过期；只能用它们补充背景，不能覆盖当前源码、配置、运行状态或新验证结果。冲突时记录冲突并以当前证据为准。
- 不复制或输出 token、密码、私钥、DSN、原始凭据 URL、完整会话内容等敏感数据；历史记录只提取与当前任务相关的最小事实。
- 完成任务后，在 `progress.md` 或 `findings.md` 记录可复用的决策、命令、坑点、验证方式和未决风险；没有新增经验时跳过。

## 历史检索与性能（优先 rg）

- 优先使用 ripgrep（`rg`）检索；无 `rg` 或确有特殊需要时才用 `grep`，且不要用系统 `grep -r` 全量扫描：本机历史语料约 8.4G（`~/.codex/sessions` 7.2G/3168 文件、`~/.codex/memories` 28M、`~/.dsh` 425M、`~/.claude/projects` 711M），macOS BSD grep 单线程、长行慢，实测 >20s 未跑完。
- 命令模板：`rg -F -l -m1 -e 'kw1' -e 'kw2' <范围>`；固定串加 `-F`，多关键词用 `-e`。实测全量 7.2G：`-F` 0.53s、正则交替 1.01s、`~/.codex/memories` 0.03s。工具自带的 Grep 工具底层即 ripgrep，优先用它。
- 检索顺序：先 `~/.codex/memories`（命中具体条目再读 1–2 个 rollout），再按日期限定 `~/.codex/sessions/2026/11/**`，最后才全量；严禁无目标扫描全部会话文件。
- 单会话最大 1.2G、单行最长 ~384KB：加 `--max-filesize 20M`，先 `-l` 定位文件再按行号定点读，不要 cat 或整行输出。
- 毫秒级反复全量查询才考虑建索引（SQLite FTS5 trigram/专用搜索引擎），不要每次现扫；冷缓存瓶颈是磁盘（~3GB/s），可用 `vmtouch` 常驻。
- 同类任务先 rg 内部文档与历史记录，确认接口、命名等约定后再执行；有明确接口时批量调 API，不要边点 UI 边摸索。

## Skill 使用

- 涉及最小实现、文件化计划、代码质量或领域建模时，按任务需要使用 `ponytail`、`planning-with-files`、`karpathy-guidelines` 和 `domain-modeling`。

## 代码规范

- 关键业务逻辑、复杂决策和异常路径必须有必要的注释与结构化日志。
- IO 密集场景优先异步实现。
- TypeScript 禁止使用 `any` 和 `as any`；公共接口按需要显式声明类型。
- 代码达到可读性阈值后拆分模块。
- 默认不保证向后兼容；破坏旧格式时记录迁移边界和影响。
- 领域概念、边界、状态模型或重要架构决策变化时，使用 `domain-modeling`，并维护 `GLOSSARY.md` 或 ADR。

## 工具提示

- 网络异常时可先执行 `source ~/proxy.sh`。
- 可使用 `gh`、`opensrc` 和 `kimi-bridge`(操作浏览器)。

<!-- CODEGRAPH_START -->
## CodeGraph

In repositories indexed by CodeGraph (a `.codegraph/` directory exists at the repo root), reach for it BEFORE grep/find or reading files when you need to understand or locate code:

- **MCP tool** (when available): `codegraph_explore` answers most code questions in one call — the relevant symbols' verbatim source plus the call paths between them, including dynamic-dispatch hops grep can't follow. Name a file or symbol in the query to read its current line-numbered source. If it's listed but deferred, load it by name via tool search.
- **Shell** (always works): `codegraph explore "<symbol names or question>"` prints the same output.

If there is no `.codegraph/` directory, skip CodeGraph entirely — indexing is the user's decision.
<!-- CODEGRAPH_END -->
