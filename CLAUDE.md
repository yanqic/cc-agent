# cc-agent

一个用于学习与实验"小型 coding agent 模式"的 Python 项目。每个 `s*_agent*.py` 是一
个递进的章节：保持 harness（循环）尽量小，把新能力以"可独立理解"的方式加进来。

## 项目结构

- `s1_agent.py` — **第 1 章：Agent Loop**。最小可用的 coding agent 模式：user
  message → model reply → 若 `tool_use` 则执行并把结果回填到 messages → 继续。
  仅暴露 `bash` 一个工具。
- `s2_agent.py` — **第 2 章：Tool dispatch + 消息归一化**。循环没变，只是把
  工具从"硬编码 if"换成 `TOOL_HANDLERS` 派发表，并新增 `normalize_messages()`
  在每次 API 调用前清洗消息（剥离下划线字段、补全缺失的 `tool_result`、合
  并相邻同角色消息）。新增 `read_file` / `write_file` / `edit_file` 三个
  工具。
- `s1_agent_loop.py` — 旧版本快照（已被 s1/s2 取代，仅作历史参考）。
- `a.txt`, `b.txt` — 临时文本，便于本地手动验证 `read_file` 等工具。

## 约定

- **章节编号即文件名**：`s<N>_<topic>.py`；同一章节的迭代可加后缀（如 `_loop`）。
- **harness 优先**：`agent_loop(...)` 自身尽量稳定，新能力通过添加工具 / 归一
  化逻辑叠加，而不是改循环结构。
- **路径安全**：所有文件类工具都强制 `path.is_relative_to(WORKDIR)`，不允许
  越界。
- **危险命令拦截**：`run_bash` 拦截 `rm -rf /`、`sudo`、`shutdown`、`reboot`、
  `> /dev/`。
- **消息格式**：发往 API 前必须经过 `normalize_messages()`，确保严格 alternation
  且 `tool_use ↔ tool_result` 一一对应。

## 运行环境

- Python ≥ 3.10
- 依赖：`anthropic`, `python-dotenv`
- 环境变量（写入 `.env`，**不要提交**）：
  - `MODEL_ID` — 使用的模型 ID
  - `ANTHROPIC_BASE_URL` — 可选；设置了 `BASE_URL` 时不要带 `AUTH_TOKEN`
  - `ANTHROPIC_API_KEY` — 直连 Anthropic 时使用

## 运行

```bash
python3 s1_agent.py     # 第 1 章 REPL
python3 s2_agent.py     # 第 2 章 REPL
```

REPL 中输入 `q` / `exit` / 空行退出。

## 后续更新流程

后续代码变更一律通过 **commit** 形式落地，便于在历史中追踪每一步演进。
