# 端到端深度 Code Review（Tech Lead 视角）

> 评审对象：本仓库（Qwen3 发布/文档/示例与基准脚本合集）  
> 评审范围：`README.md`、`docs/`、`examples/`、`docker/`、`.github/`、`.readthedocs.yaml`  
> 评审目标：系统化定位架构/耦合/冗余/Dead Code/可维护性/稳健性安全问题，并给出分阶段可执行重构方案

---

## 1. 总体架构评估

### 1.1 当前架构风格判断

- **仓库定位**：更接近“**文档站点 + 示例脚本集合**”，而不是典型的应用/服务型工程。  
- **代码形态**：`examples/` 中的 Python 脚本以**脚本式（script-oriented）**组织为主：入口函数 + 过程式逻辑 + 少量类封装（benchmark）。  
- **分层特征**：缺少稳定的“核心库层（domain / core）”，可复用能力主要靠复制粘贴；配置/运行方式分散在文档、bash 脚本、Python 脚本中。

### 1.2 主要结构性问题 Top N（按严重程度排序）

1) **可运行资产不一致（P0）**  
   - `docker/Dockerfile-cu121` 复制了不存在的路径 `../examples/sft/*`，导致镜像构建直接失败（见 2.2 模块 `docker/`）。  
   - 这类“文档/脚本/容器三处不一致”是仓库可信度与可维护性的头号杀手。

2) **重复实现与“脚本耦合”（P1）**  
   - `examples/demo/cli_demo.py` 与 `examples/demo/web_demo.py` 复制了高度相同的模型加载、流式生成、GC 逻辑（同名函数），属于典型的复制粘贴式演进，后续改动会**必然漂移**。

3) **安全边界薄弱（P0/P1）**  
   - CLI demo 的 `:conf` 命令使用 `eval()` 解析用户输入（`examples/demo/cli_demo.py`），这是明显的**任意代码执行**风险（P0）。  
   - benchmark 中 `trust_remote_code=True`（Transformers/ModelScope）属于高风险开关，应至少在文档与代码层明确风险、提供安全默认值或白名单策略（P1）。

4) **健壮性/可移植性不足（P1）**  
   - benchmark 代码直接调用 `torch.cuda.synchronize()`、`torch.cuda.max_memory_allocated()`，在无 CUDA 环境会崩溃（P1）。  
   - docker 启动脚本依赖 `sudo`、变量未引用引号、缺少严格模式与错误边界，环境稍变就会出问题（P1）。

5) **指标统计逻辑可疑（P1）**  
   - vLLM benchmark 统计时把同一个 `time_cost` 复制成 `[time_cost, time_cost]` 做平均，实际只跑了一次却当成两次统计（P1，误导性结果）。

### 1.3 建议的目标架构方向

由于仓库是“文档 + 示例”，建议目标不是做成大型框架，而是形成清晰的**示例 SDK（examples 内部的可复用库）**：

- **目标分层**：
  - `examples/common/`（或 `examples/_shared/`）：复用的“模型加载、chat template、streaming、设备选择、日志、输出落盘”能力
  - `examples/demo/`：CLI/Web demo 仅保留 UI/交互层
  - `examples/bench/`：benchmark 仅保留实验配置与执行层
  - `docker/`：容器化运行仅封装“运行环境”，不复制不属于容器的训练/示例目录
- **依赖规则**：
  - demo/bench 依赖 common；common 不反向依赖 demo/bench
  - bash 脚本不实现业务逻辑，只做参数校验与 docker 启动编排

---

## 2. 模块级 Review

> 模块划分依据：仓库顶层目录与其职责边界（文档/示例/容器/自动化/根配置）。

### 2.1 模块：根目录（`README.md`、`.readthedocs.yaml`、`.gitignore`）

#### 2.1.1 模块定位

- **建议职责**：作为项目入口，说明仓库用途、推荐路径（文档 vs 示例）、与“可运行资产”的权威指引（单一事实来源）。  
- **当前职责（现状）**：`README.md` 提供大量运行方式与外部链接；`.readthedocs.yaml` 配置文档构建。  
- **偏差与后果**：
  - README 在讲 Qwen3，但部分示例脚本仍指向 Qwen2.5（见 `examples/demo/*`），会让读者误以为示例与 Qwen3 同步，产生“跑不起来/结果不对”的体验落差。

#### 2.1.2 依赖关系与调用链

- **依赖**：无代码依赖，但形成“信息依赖”——其它模块（docker/examples/docs）运行方式会被 README 引用。  
- **不合理依赖**：README 对运行方式的描述如果与脚本/容器不一致，会造成“隐性耦合”与维护负担。

#### 2.1.3 问题清单（P0/P1/P2）

- **P1：入口文档与示例版本概念漂移**  
  - **证据**：`README.md` 介绍 Qwen3；但 `examples/demo/cli_demo.py` / `web_demo.py` 默认模型为 `Qwen/Qwen2.5-7B-Instruct`。  
  - **风险**：用户复制命令后行为与预期不一致，反馈“仓库不可用”。  
  - **建议**：在 README 的“示例”章节明确标注示例脚本支持的模型系列/最低 `transformers` 版本，并将默认 checkpoint 与 README 对齐（或在示例中改成 Qwen3，或在 README 中注明“示例仍为 Qwen2.5 legacy demo”）。

#### 2.1.4 重构建议（可执行）

- 建立 `docs/source/getting_started/quickstart.md` 与 README 之间的单一权威：README 只保留最短路径，其他细节指向 docs。  
- 为 `examples/` 添加 `examples/README.md`，集中解释“脚本适用的模型与依赖矩阵”。

---

### 2.2 模块：`docs/`（Sphinx 文档与多语言）

#### 2.2.1 模块定位

- **建议职责**：作为唯一的“可发布知识库”，描述推理/部署/量化/训练对接方式。  
- **当前职责（现状）**：`docs/source/` 提供结构化文档；`docs/locales/` 做翻译；`docs/README.md` 描述构建与翻译流程。  
- **偏差与后果**：总体边界清晰，问题主要集中在“可维护性/一致性”而非架构层面。

#### 2.2.2 依赖关系与调用链

- **依赖**：`docs/source/conf.py` 依赖 Sphinx 插件（`myst_parser`、`sphinx_design` 等）。  
- **被依赖**：ReadTheDocs 由 `.readthedocs.yaml` 指向 `docs/source/conf.py`。  
- **不合理依赖**：`conf.py` 直接 monkey patch `autodoc.ClassDocumenter`，属于全局副作用，需谨慎（见问题清单）。

#### 2.2.3 问题清单（P0/P1/P2）

- **P2：`conf.py` 的全局 monkey patch 可维护性弱**  
  - **证据**：`docs/source/conf.py` 将 `autodoc.ClassDocumenter = MockedClassDocumenter`。  
  - **风险**：Sphinx 升级或其它插件期望的行为被改变，出现难以定位的文档渲染异常。  
  - **建议**：优先使用 Sphinx 官方 hook/配置实现同效果；如必须 patch，需隔离在函数中并增加版本/行为约束说明（文档级即可）。

- **P2：文档与示例的“事实源”未统一**  
  - **证据**：仓库同时存在 README、docs、examples README；内容易漂移。  
  - **风险**：维护成本上升，读者困惑。  
  - **建议**：定义“docs 为权威”，README 仅做导航。

#### 2.2.4 重构建议（可执行）

- 增加 `docs/source/examples/`（或在现有结构中增加一节）统一描述 `examples/` 脚本用途与依赖，避免示例散落在多个 README。  
- 在 `docs/README.md` 增补“本地构建校验命令”（如 `make html` 的最小版本要求），并将依赖与 Python 版本写清楚。

---

### 2.3 模块：`examples/demo/`（CLI/Web chat demo）

#### 2.3.1 模块定位

- **建议职责**：提供“最低学习成本”的交互式 demo；重点是 UX、参数可控、安全默认值。  
- **当前职责（现状）**：实现 CLI 与 Gradio Web UI，内部包含模型加载、对话拼装、流式生成、历史管理等。  
- **偏差与后果**：
  - UI 与核心逻辑混在一起，导致 CLI/Web 两份代码重复且难以统一升级（例如切换 Qwen3 thinking/no-thinking、统一 generation config 策略等）。

#### 2.3.2 依赖关系与调用链

- **依赖**：
  - CLI：`torch`、`transformers`（`AutoModelForCausalLM/AutoTokenizer/TextIteratorStreamer`）  
  - Web：`gradio`、`torch`、`transformers`
- **调用链（核心）**：
  - `main()` → `_load_model_tokenizer()` → `_chat_stream()`（Thread + streamer）→ 输出/更新 history
- **不合理依赖**：
  - CLI 的 `:conf` 命令直接 `eval()` 用户输入（跨越了安全边界）。

#### 2.3.3 问题清单（P0/P1/P2）

- **P0：CLI demo 使用 `eval()` 解析用户输入，存在任意代码执行风险**  
  - **证据**：`examples/demo/cli_demo.py` 的 `:conf <key>=<value>` 分支中 `conf_value = eval(conf_value_str)`。  
  - **风险**：用户可执行任意 Python 代码（读写文件、网络访问、命令执行等）。即使是“本地 demo”，也可能被嵌入教程/容器/云环境导致安全事故。  
  - **建议**：
    - 使用 `ast.literal_eval()` 替换 `eval()`；或只允许简单标量（int/float/bool/str）并显式解析。
    - 对可修改的 `generation_config` key 做白名单（如 `temperature/top_p/top_k/max_new_tokens/repetition_penalty` 等），避免用户改出不可控状态。

- **P1：核心逻辑复制粘贴，导致双维护与行为漂移**  
  - **证据**：CLI 与 Web 均存在 `_load_model_tokenizer()`、`_chat_stream()`、`_gc()` 的同构实现。  
  - **风险**：修复 bug/新增特性需要改两份；很容易出现“CLI 修了，Web 没修”。  
  - **建议**：抽取到 `examples/common/chat.py`（示例命名）：
    - `load_model_and_tokenizer(checkpoint_path, cpu_only) -> (model, tokenizer)`
    - `iter_chat_stream(model, tokenizer, query, history) -> Iterator[str]`
    - `gc_cuda_if_available()`

- **P1：设备/资源管理策略过于隐式**  
  - **证据**：`device_map="auto"` + `torch_dtype="auto"` 默认行为依赖本机环境；CLI 的清屏会频繁触发 `_gc()`。  
  - **风险**：不同机器行为差异大，且频繁 GC 可能造成性能抖动。  
  - **建议**：把“设备选择策略”显式化：`--device cpu|cuda|auto`；GC 仅在 `:clear` 或 `:clear-history` 时触发，并记录显存释放结果（可选）。

- **P2：可测试性几乎为零**  
  - **证据**：全部为脚本入口；无可导入的纯函数；无最小 smoke test。  
  - **风险**：重构易引入回归。  
  - **建议**：最小化增加 `examples/common/` 后，可以对“对话拼装与 chat_template 调用”写一个不加载模型的单测（只测字符串拼装与参数流转）。

#### 2.3.4 重构建议（可执行）

**建议拆分结构（示例）**

```
examples/
  common/
    __init__.py
    model.py        # load_model_and_tokenizer, device selection
    chat.py         # build_conversation, iter_chat_stream
    safety.py       # parse_generation_conf (literal_eval + whitelist)
  demo/
    cli_demo.py     # 只做 CLI 交互与命令处理
    web_demo.py     # 只做 Gradio UI 与状态管理
```

**接口建议（伪代码）**

```text
def parse_kv_config(pairs: list[str], allowed_keys: set[str]) -> dict:
    # 使用 ast.literal_eval + 白名单

def load_model_and_tokenizer(checkpoint: str, device: str, dtype: str, max_new_tokens: int) -> (model, tokenizer):

def iter_chat_stream(model, tokenizer, query: str, history: list[tuple[str, str]], *, enable_thinking: bool | None) -> Iterator[str]:
```

---

### 2.4 模块：`examples/speed-benchmark/`（Transformers / vLLM 基准脚本）

#### 2.4.1 模块定位

- **建议职责**：提供可复现实验的 benchmark：参数清晰、统计正确、环境不满足时给出可理解的错误提示。  
- **当前职责（现状）**：
  - `speed_benchmark_transformers.py`：用 Transformers/ModelScope 直接 `generate` 测 tokens/s 与显存  
  - `speed_benchmark_vllm.py`：用 vLLM 做单次推理并输出吞吐
- **偏差与后果**：
  - 统计与实验设计不严谨（单次测量、可疑平均），会输出误导性结果；异常与环境差异处理不足。

#### 2.4.2 依赖关系与调用链

- **依赖**：
  - Transformers benchmark：`torch`、`transformers` 或 `modelscope`
  - vLLM benchmark：`vllm`、`transformers/modelscope` 的 tokenizer
- **调用链（Transformers）**：
  - `main()` 设置 `CUDA_VISIBLE_DEVICES` → `SpeedBenchmarkTransformers.__init__()` 加载模型/配置 → `run()` 构造 dummy 输入 → `model.generate()` → 计算 tokens/s、显存 → 写 CSV
- **调用链（vLLM）**：
  - `main()` 设置 env → 构造 `SamplingParams` 与 `experiment_config` → `SpeedBenchmarkVllm.__init__()` 构造 `LLM` 与 tokenizer → `run()` warmup → `run_infer()` → `collect_statistics()` → 写 CSV

#### 2.4.3 问题清单（P0/P1/P2）

- **P1：CUDA 假设导致无 GPU 环境直接崩溃**  
  - **证据**：`speed_benchmark_transformers.py` 中无条件调用 `torch.cuda.synchronize()`、遍历 `torch.cuda.device_count()` 并读取 `max_memory_allocated()`。  
  - **风险**：在 CPU-only 或非 CUDA 环境运行立即异常；无法给出友好的失败原因。  
  - **建议**：以 `torch.cuda.is_available()` 为守卫；否则跳过显存指标并在结果中标记 `gpu_memory_cost=N/A`。

- **P1：vLLM benchmark 统计逻辑可疑，结果可能失真**  
  - **证据**：`speed_benchmark_vllm.py` 在 `collect_statistics()` 传入 `[time_cost, time_cost]`，实际只测一次却当作两次（并且 warmup 默认 0）。  
  - **风险**：吞吐与时间统计不可信，影响决策。  
  - **建议**：
    - 引入 `--repeat N`（默认 3）并真实测 N 次，记录均值/方差/分位数；至少不要复制同一数据。

- **P1：`trust_remote_code=True` 的默认启用缺少安全提示与开关**  
  - **证据**：Transformers/ModelScope benchmark 加载 tokenizer/model/config 时启用 `trust_remote_code`。  
  - **风险**：加载第三方仓库代码执行（供应链风险）。  
  - **建议**：默认关闭或在 CLI 参数显式要求 `--trust-remote-code`；并在输出中提示风险。

- **P2：实验参数与输出格式分散/重复**  
  - **证据**：两套 benchmark 都写 CSV、都做 model_id/path 的字符串归一化，但实现方式不同。  
  - **风险**：扩展更多后端（TGI/SGLang）时重复更严重。  
  - **建议**：抽取 `examples/common/results.py`：`normalize_model_id()`、`write_csv_row()`、`timestamp()` 等。

#### 2.4.4 重构建议（可执行）

- 把“实验配置解析（argparse）”与“执行器”分离：  
  - `bench/config.py`：定义 `ExperimentConfig`（dataclass）  
  - `bench/transformers_runner.py`、`bench/vllm_runner.py`：只接收 config 执行并返回 `BenchmarkResult`
- 引入统一结果结构（示例字段）：
  - `backend`、`model_id_or_path`、`context_len`、`out_len`、`tp_size`、`time_s`、`tokens_per_second`、`gpu_mem_gb`、`env`（CUDA_VISIBLE_DEVICES 等）

---

### 2.5 模块：`examples/gcu-support/`（GCU 推理示例）

#### 2.5.1 模块定位

- **建议职责**：提供面向特定硬件后端（GCU）的最小可运行示例，强调“与标准 Transformers 的差异点”。  
- **当前职责（现状）**：`README.md` 说明环境与步骤；`gcu_demo.py` 提供快速推理代码。  
- **偏差与后果**：示例代码中存在“看起来要做迁移，但实际未落地”的残留（未使用导入、设备策略混乱），容易误导使用者。

#### 2.5.2 依赖关系与调用链

- **依赖**：`torch_gcu`（可选）、`transformers`。  
- **调用链**：文件顶层即执行：导入 → from_pretrained → apply_chat_template → generate → decode。

#### 2.5.3 问题清单（P0/P1/P2）

- **P1：Dead Code / 未使用导入：`transfer_to_gcu`**  
  - **证据**：`gcu_demo.py` 导入 `from torch_gcu import transfer_to_gcu`，但全文件未使用。  
  - **风险**：读者以为必须调用 transfer；但实际代码路径没有；增加困惑与维护成本。  
  - **建议**：要么删除导入与 README 对应段落，要么真正使用它并解释什么时候需要（例如把模型/inputs transfer 到 GCU）。

- **P1：设备与模型加载策略不一致**  
  - **证据**：`device="gcu"`；但模型加载使用 `device_map="auto"`（可能映射到其它设备），而输入 `tokenizer(...).to(device)` 强制到 gcu。  
  - **风险**：跨设备张量导致运行时报错或性能异常。  
  - **建议**：显式统一策略：要么模型也固定在 gcu（若后端支持），要么输入跟随 `model.device`。

- **P2：脚本式顶层执行不利于复用与测试**  
  - **证据**：无 `main()`；导入即执行。  
  - **风险**：无法作为模块复用；难以写 smoke test。  
  - **建议**：加 `main()` 与 argparse（模型名、max_new_tokens 等）。

#### 2.5.4 重构建议（可执行）

- `gcu_demo.py` 改为：
  - `def main():` 中执行
  - `--device gcu` 与 `--device-map` 参数互斥校验
  - 明确说明 `torch_gcu` 缺失时如何 graceful fallback

---

### 2.6 模块：`examples/llama-factory/`（训练配置与文档）

#### 2.6.1 模块定位

- **建议职责**：提供第三方训练框架（LLaMA-Factory）的配置模板与教程链接。  
- **当前职责（现状）**：包含若干 `.yaml` 配置与 `finetune-zh.md` 教程。  
- **偏差与后果**：总体合理，但与“Qwen3”版本关系需要更明确（当前文件名是 qwen2-*）。

#### 2.6.2 依赖关系与调用链

- **依赖**：无直接代码依赖，属于配置/文档模块。  
- **被依赖**：被用户手动引用执行。

#### 2.6.3 问题清单（P0/P1/P2）

- **P2：版本命名与仓库主题不一致**  
  - **证据**：配置文件名 `qwen2-7b-*.yaml`，仓库主题为 Qwen3。  
  - **风险**：读者误解适用范围，或直接套用导致失败。  
  - **建议**：在目录 README（建议新增）中明确适用版本；如已过时，迁移到 `examples/legacy/` 并标注。

#### 2.6.4 重构建议（可执行）

- 增加 `examples/llama-factory/README.md`：
  - 说明适用模型系列、最低依赖版本、与官方文档的映射关系（链接到 `docs/source/training/*`）。

---

### 2.7 模块：`docker/`（容器化 Demo）

#### 2.7.1 模块定位

- **建议职责**：提供可复现的运行环境，把用户从“装依赖地狱”中解放出来；脚本仅做启动编排。  
- **当前职责（现状）**：
  - `docker_cli_demo.sh` / `docker_web_demo.sh`：拉取镜像、挂载 checkpoint、运行 python demo  
  - `Dockerfile-cu121`：构建一个包含 torch/transformers/vllm/flash-attn 的镜像，并拷贝示例脚本
- **偏差与后果**：Dockerfile 与仓库文件结构不一致，导致构建失败；bash 脚本的健壮性不足。

#### 2.7.2 依赖关系与调用链

- **依赖**：Docker daemon、NVIDIA runtime（`--gpus all`）。  
- **调用链**：bash 校验 checkpoint → `docker pull` → `docker run ... python cli_demo.py|web_demo.py`

#### 2.7.3 问题清单（P0/P1/P2）

- **P0：`Dockerfile-cu121` 引用不存在的路径，导致构建失败**  
  - **证据**：`Dockerfile-cu121` 中 `COPY ../examples/sft/* ./`，但仓库不存在 `examples/sft/`。  
  - **风险**：CI/用户本地构建直接失败；属于“不可运行”级别问题。  
  - **建议**：删除该 COPY，或改为实际存在路径（例如只 COPY `examples/demo/*`），并为 finetune 另建可选 layer/不同 Dockerfile。

- **P1：bash 脚本未引用引号、未启用严格模式，存在路径/空格/注入风险**  
  - **证据**：`if [ ! -e ${QWEN_CHECKPOINT_PATH}/config.json ]; then` 等处未对变量加引号；无 `set -euo pipefail`。  
  - **风险**：路径含空格会误判；参数可构造导致意外行为；错误不易被捕获。  
  - **建议**：统一：
    - `set -euo pipefail`
    - 所有变量引用加双引号
    - 参数校验失败时输出清晰 usage

- **P1：对 `sudo docker` 的硬编码降低可移植性**  
  - **证据**：脚本使用 `sudo docker pull/run`。  
  - **风险**：在无 sudo/已加入 docker group 的环境不友好；在受限环境直接失败。  
  - **建议**：允许通过环境变量或检测 `docker` 权限决定是否加 sudo（或文档注明）。

- **P2：容器内运行端口/网络绑定与宿主映射写死**  
  - **证据**：web demo 固定容器 `--server-port 80`，宿主映射到 `${PORT}:80`。  
  - **风险**：与其它服务冲突时排障成本高。  
  - **建议**：支持 `--container-port` 参数或统一使用 7860 等常用端口，减少心智负担。

#### 2.7.4 重构建议（可执行）

- 将 docker 资产拆成“基础运行镜像”和“示例镜像”：
  - `Dockerfile.base-cu121`：只装依赖
  - `Dockerfile.demo-cu121`：基于 base COPY `examples/demo/*`
- 为 bash 增加 `docker/common.sh`（或直接在两个脚本内复用函数）：
  - `ensure_checkpoint_valid()`
  - `docker_cmd()`（是否 sudo）
  - `run_cli_demo()` / `run_web_demo()`

---

### 2.8 模块：`.github/`（Issue 模板与自动化）

#### 2.8.1 模块定位

- **建议职责**：维护项目协作流程（issue 模板、自动化策略、CI）。  
- **当前职责（现状）**：主要为 issue 模板与 stale/lock 自动化。  
- **偏差与后果**：结构清晰，问题集中在“工程化补齐”而非代码质量。

#### 2.8.2 依赖关系与调用链

- **依赖**：GitHub Actions（`actions/stale@v9`、`dessant/lock-threads@v5`）。  
- **调用链**：定时触发 → 标记 stale/close/lock。

#### 2.8.3 问题清单（P0/P1/P2）

- **P2：缺少对 `examples/` 的基本 CI 验证**  
  - **证据**：当前 workflow 不包含 lint/静态检查。  
  - **风险**：小改动也可能引入语法/风格问题而无人知晓。  
  - **建议**：增加最轻量的 CI（如 `python -m compileall examples` + `ruff`），避免引入重依赖。

#### 2.8.4 重构建议（可执行）

- 增加 `ci.yml`：  
  - `ruff check examples`（或 `flake8`）  
  - `python -m compileall examples`  
  - 对 docs 可选：`pip install -r docs/requirements-docs.txt && sphinx-build -M html ...`（如成本可接受）

---

## 3. Dead Code 与冗余专项

### 3.1 Dead Code 候选列表（函数/类/文件）

> 说明：此处“Dead Code”按**静态证据**判断：导入未引用、变量/分支永远不触发、或明显的残留实现。由于仓库以脚本为主，无法通过全量运行时覆盖来 100% 确认。

- **`examples/gcu-support/gcu_demo.py`**
  - `transfer_to_gcu`：导入但未使用（高置信 Dead Code）。
- **`examples/demo/cli_demo.py`**
  - `response` 初始化为 `""`，随后仅作为临时变量使用；不算 Dead Code，但存在冗余变量/可简化。  
  - `:conf` 的 `eval()` 属于危险实现（非 Dead，但建议替换）。
- **`examples/speed-benchmark/speed_benchmark_vllm.py`**
  - `[time_cost, time_cost]` 的重复数据属于“统计逻辑残留/占位实现”，应视为 **疑似 dead/placeholder logic**（高置信）。

### 3.2 重复逻辑地图（重复实现/重复配置/重复拼装）

- **重复：模型加载逻辑**
  - `examples/demo/cli_demo.py::_load_model_tokenizer`
  - `examples/demo/web_demo.py::_load_model_tokenizer`
  - `examples/speed-benchmark/speed_benchmark_transformers.py::__init__`（概念上相同：from_pretrained + device/dtype/device_map）
  - **建议保留**：抽成 `examples/common/model.py` 的一份权威实现；benchmark 可用不同参数但复用底层实现。

- **重复：chat template 拼装 + streaming**
  - `examples/demo/cli_demo.py::_chat_stream`
  - `examples/demo/web_demo.py::_chat_stream`
  - vLLM benchmark 也实现了 `create_query` 使用 chat template（不同目的，但可共用“对话构建器”）
  - **建议保留**：`examples/common/chat.py`，提供统一 `build_conversation(history, query)`。

- **重复：结果输出落盘**
  - Transformers benchmark 与 vLLM benchmark 都写 CSV，路径命名/时间戳实现不同
  - **建议保留**：抽 `examples/common/results.py`。

---

## 4. 重构路线图与优先级（P0/P1/P2）

> 原则：避免“大爆炸式重构”，优先保证可运行与安全边界；每一步都能独立合并（小 PR），并用最小验证闭环。

### 4.1 P0（必须改：正确性/稳定性/安全）

1) **修复 Dockerfile 构建失败**
   - **范围**：`docker/Dockerfile-cu121`
   - **迁移步骤**：
     - 删除或修正 `COPY ../examples/sft/* ./` 为实际存在路径（建议只 COPY demo）
     - 若需要 finetune/训练环境，新增独立 Dockerfile
   - **风险与回滚**：
     - 风险：改变镜像内容影响下游脚本
     - 回滚：保留旧 Dockerfile（改名 `Dockerfile-cu121.legacy`）或通过 build args 控制 COPY
   - **验证方式**：
     - `docker build -f docker/Dockerfile-cu121 .`（至少能成功构建）
   - **PR 拆分**：单独 PR（只改 Dockerfile），避免与其它重构耦合

2) **移除 CLI demo 的 `eval()`**
   - **范围**：`examples/demo/cli_demo.py`
   - **迁移步骤**：
     - 替换为 `ast.literal_eval`
     - 加白名单 + 失败提示（保持 UX）
   - **风险与回滚**：
     - 风险：用户以前能输入任意表达式（虽不安全），现在会失败
     - 回滚：提供 `--unsafe-eval-conf` 明确开关（默认关闭）
   - **验证方式**：
     - 纯单元验证：对 `:conf temperature=0.7`、`:conf top_p=0.9` 等输入行为正确
   - **PR 拆分**：单独 PR（安全修复）

### 4.2 P1（尽快改：扩展性/协作效率/结果可信）

1) **抽取 `examples/common/` 复用库，消除 demo 复制粘贴**
   - **范围**：`examples/demo/*` + 新增 `examples/common/*`
   - **迁移步骤**：
     - 先抽 `_chat_stream` 与 `_gc`（最小可行）
     - 再抽 `load_model_and_tokenizer`
     - CLI/Web 仅保留交互与 UI
   - **风险与回滚**：
     - 风险：重构引入行为差异（streamer 超时、history 拼装）
     - 回滚：保留旧实现一段时间（`legacy_*`），或通过 feature flag 切换
   - **验证方式**：
     - `python -m py_compile`/`compileall`，以及最小 smoke：构建输入字符串但不真的加载模型（避免重依赖）
   - **PR 拆分**：
     - PR1：新增 common（不改现有）
     - PR2：迁移 web_demo
     - PR3：迁移 cli_demo

2) **benchmark 统计与健壮性修正**
   - **范围**：`examples/speed-benchmark/*.py`
   - **迁移步骤**：
     - 增加 `--repeat`，真实多次运行（vLLM/Transformers 都支持）
     - CUDA 守卫：无 CUDA 则跳过同步与显存统计
   - **风险与回滚**：
     - 风险：输出字段变化影响下游解析
     - 回滚：保持旧 CSV 字段，同时新增扩展字段（向后兼容）
   - **验证方式**：
     - CPU 环境：脚本应能运行到“友好失败/跳过 GPU 指标”而不是崩溃
   - **PR 拆分**：Transformers 与 vLLM 分开改，便于回滚

3) **GCU demo 设备策略与 dead import 清理**
   - **范围**：`examples/gcu-support/gcu_demo.py` + `README.md`
   - **迁移步骤**：
     - 删除未使用导入或补齐真正的 transfer 逻辑
     - 加 `main()` + argparse，避免 import 即执行
   - **验证方式**：
     - 在没有 `torch_gcu` 的环境中应能给出提示而非堆栈（若不支持则显式退出）

### 4.3 P2（可逐步治理：风格/工程规范）

1) **工程化最小闭环（lint/静态检查）**
   - **范围**：新增 `.github/workflows/ci.yml`，新增 `pyproject.toml`（如选用 ruff）
   - **验证方式**：CI 通过
   - **PR 拆分**：单独 PR

2) **文档与示例的“单一事实源”治理**
   - **范围**：README 与 docs 的导航关系、`examples/README.md` 新增
   - **验证方式**：文档构建通过、链接可达

---

## 5. 推荐的工程化增强（可选）

### 5.1 目录结构与分层规范（建议模板）

```
docs/                      # 权威文档
examples/
  common/                  # 可复用的示例库（无 UI）
  demo/                    # CLI/Web UI
  bench/                   # benchmark runners
  gcu-support/             # 特定硬件后端示例（可保持独立）
docker/                    # 容器化与脚本
```

### 5.2 代码规范与静态检查

- **lint/format**：推荐 `ruff`（一体化，配置简单），只对 `examples/**/*.py` 生效。  
- **type check（可选）**：若未来要扩展为可复用 SDK，可逐步引入 `pyright`。

### 5.3 测试策略（适配“示例仓库”）

- **单测（轻量）**：对 `examples/common/` 的纯函数（配置解析、对话拼装、结果落盘）写 tests。  
- **集成测试（轻量 smoke）**：只验证脚本能启动解析参数与构造输入，不要求下载模型（避免 CI 成本爆炸）。  
- **契约测试（可选）**：对输出 CSV 字段做 schema 校验，避免后续改动破坏下游工具。

### 5.4 可观测性（日志、指标、错误追踪）

- benchmark 统一 logger（文件/控制台），输出 `experiment_config` 的同时记录环境变量（CUDA_VISIBLE_DEVICES、VLLM_*）。  
- demo 对关键异常（下载失败、OOM）给出可操作的提示（例如建议降低 `max_new_tokens` 或切换 `--cpu-only`）。

---

## 附：Quick Wins（可立即修复）

- 替换 `eval()` → `ast.literal_eval()`（P0，安全）  
- 修复 `Dockerfile` 的无效 COPY（P0，可运行性）  
- vLLM benchmark 去掉 `[time_cost, time_cost]` 占位统计（P1，结果可信）  
- Transformers benchmark CUDA 守卫（P1，可移植性）  
- 清理 `transfer_to_gcu` 未使用导入或补齐逻辑（P1，减少困惑）

