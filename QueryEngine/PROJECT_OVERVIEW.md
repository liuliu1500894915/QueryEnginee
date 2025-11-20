# QueryEngine 项目代码导览

本项目提供一个可配置的深度搜索 Agent，用 OpenAI 兼容模型驱动 Tavily 搜索，按照“规划 → 检索 → 总结 → 反思 → 报告”流程生成 Markdown 报告。下文按模块梳理核心代码，方便快速了解各组件职责与交互关系。

## Agent 入口
- **`agent.py` 的 `DeepSearchAgent`** 统一加载配置、创建 LLM 客户端和 Tavily 工具集，并依次运行结构规划、段落处理、报告整理等步骤。其 `research` 方法串联整个流程，并在需要时持久化报告和中间状态。节点初始化由 `_initialize_nodes` 完成，搜索执行统一走 `execute_search_tool`。最终报告在 `_generate_final_report` 里通过格式化节点生成，失败时会回退到手工格式化。【F:agent.py†L12-L203】【F:agent.py†L205-L266】【F:agent.py†L302-L348】【F:agent.py†L350-L393】

## LLM 封装
- **`llms/base.py` 的 `LLMClient`** 对 OpenAI 兼容接口做了一层包装，自动附加当前时间前缀，支持带重试的普通/流式调用（`invoke`、`stream_invoke`、`stream_invoke_to_string`），并允许通过 `QUERY_ENGINE_API_KEY`、`QUERY_ENGINE_MODEL_NAME`、`QUERY_ENGINE_BASE_URL` 配置目标模型。【F:llms/base.py†L1-L117】

## 节点流水线
- **基类**：`nodes/base_node.py` 定义了节点通用接口和带状态写入的 `StateMutationNode`，为后续节点提供日志与输入校验入口。【F:nodes/base_node.py†L1-L57】
- **搜索节点**：`nodes/search_node.py`（未在此详情展开）负责生成初次/反思阶段的搜索查询与工具选择，供 Agent 调用 Tavily 工具。
- **总结节点**：`nodes/summary_node.py` 的 `FirstSummaryNode` 与 `ReflectionSummaryNode` 读取搜索结果，利用流式 LLM 生成段落总结；其中 `FirstSummaryNode` 包含 JSON 清洗、容错修复及论坛主持发言注入等逻辑以保证输出稳定。【F:nodes/summary_node.py†L1-L164】
- **格式化节点**：`nodes/formatting_node.py` 负责把所有段落的最新状态整合为最终报告，若 LLM 格式化失败会回退到手工拼装（详见代码注释）。
- **结构节点**：`nodes/report_structure_node.py` 规划报告标题和段落草稿，并写入全局 `State`（详见文件注释）。

## 状态管理
- **`state/state.py`** 定义 `State`（全局）、`Paragraph`（段落）、`Research`（段落研究进度）与 `Search`（单条搜索记录）四类数据结构。`State` 负责追踪查询、段落列表、最终报告及完成标记，提供序列化/反序列化、进度摘要等方法；`Research` 记录搜索历史、总结与反思次数，并支持批量写入搜索结果。【F:state/state.py†L1-L116】【F:state/state.py†L118-L188】【F:state/state.py†L190-L238】

## Tavily 搜索工具集
- **`tools/search.py` 的 `TavilyNewsAgency`** 封装 Tavily 客户端并暴露六个面向 Agent 的工具：通用搜索、深度分析、24 小时/一周内新闻、按日期范围搜索、新闻图片搜索。内部 `_search_internal` 统一补充 `topic='general'` 并把 Tavily 返回映射到 `TavilyResponse` 数据类，包含 `published_date` 等字段。【F:tools/search.py†L1-L117】【F:tools/search.py†L119-L234】

## 配置与实用函数
- **`utils/config.py`** 使用 `pydantic-settings` 读取 `.env` 或环境变量，集中管理 LLM 与 Tavily 的密钥、模型名、重试与输出目录等参数，并提供 `print_config` 输出配置摘要，默认生成报告存放于 `reports/` 目录。【F:utils/config.py†L1-L62】【F:utils/config.py†L64-L113】
- 其它辅助函数（如 `utils/text_processing.py`、`utils/retry_helper.py`）为节点提供 JSON 清洗、重试策略等支持，可按需求查看源码。

## 运行路径总结
1. 初始化 `DeepSearchAgent`，创建 LLM 客户端与 Tavily 工具集并准备节点与状态。
2. 通过 `ReportStructureNode` 生成报告标题与段落草稿，写入 `State`。
3. 针对每个段落：使用搜索节点生成查询与工具 → 调用 Tavily 获取结果 → 由总结节点生成段落内容 → 根据配置执行反思循环、追加搜索与总结。
4. 汇总全部段落最新内容由格式化节点生成 Markdown 报告，可选保存报告与中间 `State` 快照。

希望这份导览能帮助快速理解和扩展项目。若需深入某个环节，可从上述路径跳转到对应文件查看实现细节。
