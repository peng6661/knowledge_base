# knowledge_base

面向设备说明书 / 产品手册的 RAG 知识库项目。核心是一条基于 **LangGraph** 的文档导入流水线：把 PDF 交给 MinerU 解析成 Markdown，再经过切片、主体识别、BGE-M3 混合向量化，最终写入 Milvus，为后续检索问答提供数据基础。

> **当前进度**：流水线骨架与基础设施已就位。`node_entry`（文件类型识别）和 `node_pdf_to_md`（MinerU 解析 + ZIP 下载解压）已实现；`node_md_img`、`node_document_split`、`node_item_name_recognition`、`node_bge_embedding`、`node_import_milvus` 仍是 TODO 占位节点。底层工具（Milvus 混合检索、BGE-M3 向量、MongoDB 会话记录、MinIO、日志、任务进度 SSE）已经可用。

## 主要能力

- **可编排的导入流程**：7 个节点，按输入扩展名（`.pdf` / `.md`）条件路由，支持 `invoke` 与 `stream` 两种执行方式，可逐节点观察状态变化。
- **PDF → Markdown**：调用 MinerU 批量接口上传 PDF、轮询解析任务（最长 10 分钟）、下载 ZIP、解压并将 `full.md` 重命名为文档名。
- **混合检索底座**：BGE-M3 同时生成 dense / sparse 向量，Milvus 侧用 `WeightedRanker` 做加权融合，并按 `item_name` 预留了幂等清理思路。
- **配套基础设施**：MongoDB 保存会话历史、MinIO 保存图片资源、Loguru 按天轮转日志、内存态任务追踪 + SSE 推送节点进度。
- **配置与代码分离**：外部服务地址、密钥、模型路径统一放在 `.env`，模板见 `.env.example`。

## 工作流

```mermaid
flowchart TD
    A[node_entry 校验路径 / 判断文件类型] -->|PDF| B[node_pdf_to_md MinerU 解析]
    A -->|Markdown| C[node_md_img 图片处理 · TODO]
    B --> C
    C --> D[node_document_split 文档切分 · TODO]
    D --> E[node_item_name_recognition 主体识别 · TODO]
    E --> F[node_bge_embedding BGE-M3 向量化 · TODO]
    F --> G[node_import_milvus 向量入库 · TODO]
    G --> H[END]
```

节点统一继承 `NodeBase`，由基类提供启动/完成日志、任务状态登记和异常透传；子类只需实现 `process(state)`。`ImportGraphState` 是贯穿全流程的 `TypedDict`，用 `create_default_state(**overrides)` 创建，避免遗漏字段和全局状态污染。

## 目录结构

```text
knowledge_base/
├── app/
│   ├── clients/          # Milvus / MinIO / MongoDB 客户端封装
│   ├── conf/             # 配置类，统一从 .env 读取
│   ├── core/             # 日志（Loguru）、Prompt 加载
│   ├── import_process/agent/
│   │   ├── state.py      # 工作流状态与默认值
│   │   ├── node_base.py  # 节点基类：日志 / 任务追踪 / 异常
│   │   ├── kb_import_workflow.py  # 推荐入口：可复用工作流类
│   │   ├── main_graph.py          # 函数式版本与调试入口
│   │   └── nodes/        # 7 个业务节点实现
│   ├── lm/               # BGE-M3 / Reranker / LLM 工具
│   ├── tool/             # 模型下载脚本（BGE-M3、Reranker）
│   └── utils/            # SSE、任务追踪、格式化、路径等工具
├── prompts/              # 主体识别、查询改写、答案生成等提示词
├── test/                 # 零散测试脚本
├── doc/                  # 本地原始 PDF（不入库）
├── output/               # 解析产物（不入库）
├── .env.example          # 配置模板（含逐项注释）
└── pyproject.toml        # 依赖声明
```

## 快速开始

### 1. 环境准备

- Python ≥ 3.11，推荐用 [uv](https://docs.astral.sh/uv/) 管理环境。
- 可用的 Milvus、MongoDB、MinIO 服务。
- MinerU API Token（PDF 解析）和大模型 API Key（阿里云百炼兼容模式）。

### 2. 安装依赖

```bash
uv sync
```

当前 `pyproject.toml` 尚未列全代码里实际用到的包，首次运行前请补装：

```bash
uv add "pymilvus>=2.4,<2.6" requests python-dotenv
```

### 3. 配置 `.env`

```bash
cp .env.example .env
```

按注释填写，重点配置项：

| 分组 | 关键变量 | 说明 |
| --- | --- | --- |
| MinerU | `MINERU_API_TOKEN`、`MINERU_BASE_URL` | PDF 解析服务，Token 必填 |
| LLM / VLM | `OPENAI_API_KEY`、`OPENAI_BASE_URL`、`LLM_DEFAULT_MODEL`、`VL_MODEL` | 兼容 OpenAI 接口的大模型 / 视觉模型 |
| MinIO | `MINIO_ENDPOINT`、`MINIO_ACCESS_KEY`、`MINIO_SECRET_KEY`、`MINIO_BUCKET_NAME` | 图片对象存储，桶会自动创建并配置只读策略 |
| 向量模型 | `BGE_M3_PATH`、`BGE_M3`、`BGE_DEVICE`、`BGE_FP16` | 本地模型路径或 ModelScope 标识，无 GPU 时用 `cpu` |
| Milvus | `MILVUS_URL`、`CHUNKS_COLLECTION`、`EMBEDDING_DIM` | 向量库地址与切片集合 |
| MongoDB | `MONGO_URL`、`MONGO_DB_NAME` | 会话历史存储 |
| 日志 | `LOG_CONSOLE_ENABLE/LEVEL`、`LOG_FILE_ENABLE/LEVEL`、`LOG_FILE_RETENTION` | 控制台与文件日志独立开关 |
| 路径 | `MD_ROOT_DIR`、`MODELSCOPE_CACHE`、`HF_HOME` | 中间文件与模型缓存目录 |

> `.env` 含密钥，已加入 `.gitignore`，不要提交到仓库。

如本机没有模型，可用 `python -m app.tool.download_bgem3` / `python -m app.tool.download_reranker` 下载到缓存目录。

### 4. 运行导入流程

推荐通过 `KBImportWorkflow` 调用，修改示例里的路径即可：

```python
from app.import_process.agent.kb_import_workflow import KBImportWorkflow
from app.import_process.agent.state import create_default_state

state = create_default_state(
    task_id="task_001",
    local_file_path="D:/manuals/万用表的使用.pdf",
    local_dir="./output",   # PDF 流程必填：存放 ZIP 与解析结果
)

# 非流式：跑完返回最终状态
# final_state = KBImportWorkflow.create_and_run(state)

# 流式：每个节点结束后拿到一次状态
for chunk in KBImportWorkflow.create_and_run(state, stream=True):
    node_name, node_state = next(iter(chunk.items()))
    print(node_name, node_state.get("md_path", ""))
```

也可以直接运行 `python -m app.import_process.agent.kb_import_workflow`（示例路径在 `if __name__ == "__main__"` 中），或用 `main_graph.py` 查看函数式写法与 ASCII 流程图。

## 已知事项

- 后 5 个节点目前只打印日志、原样返回状态；要跑通"切片 → 向量 → 入库"需要补齐它们的 `process()`。
- `pyproject.toml` 的依赖清单不完整，见"安装依赖"一节。
- 两个入口的路由优先级略有差异：`main_graph.py` 优先 PDF，`kb_import_workflow.py` 优先 Markdown；推荐使用后者。
- 任务追踪是单进程内存态，多进程 / 多实例部署需要换成 Redis 等共享存储。
- `app/clients/minio_utils.py` 在模块导入时就会连接 MinIO 并设置桶策略，服务不可用会直接报错。
- `doc/`、`output/`、`logs/`、`.venv/`、`.env` 均不纳入版本管理。

## License

Apache License 2.0，详见 [LICENSE](LICENSE)。
