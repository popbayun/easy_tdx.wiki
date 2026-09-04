# AI 解读

量化工具最大的门槛从来不是取数，而是**看不懂报告**：25 项绩效指标、Walk-Forward 逐窗、α/β/信息比率、S-D 评级……对普通人就是天书。AI 解读把「读报告」这件事外包给你自己的模型——**你只做决策**。

## 配置模型（AI 设置页 `/llm`）

9 家 Provider 开箱即用：DeepSeek / 通义千问 / **智谱 GLM** / Kimi / MiniMax / OpenAI / Claude / **Ollama 本地免 Key** / 自定义任意 OpenAI 兼容网关。

- API 地址与模型名可改，连通性一键测试
- 配置落盘 `~/.easy_tdx/llm.json`，环境变量可兜底
- **你的 Key 只属于你**：本工具不代管、不代理、不经手第三方

## 一键直接解读

回测页（含组合回测、策略库多策略组合）跑完后点 **🤖 AI 解读**：整份报告（配置 + 25 项指标 + Walk-Forward 逐窗 + 一条龙评估 + 评级 + 成交摘要）自动组装成结构化提示词，作为**后台任务**发给你的模型——前端轮询进度、刷新页面不丢结果。

模型返回：

- 「做了十几年量化的老手朋友」口吻的通俗解读
- 改进建议（参数 / 风控 / 适用行情）
- **0-10 信心分**与「该不该执行」行动刻度

## 解读历史（`/ai-history`）

- 每次解读自动归档：提问 + 正文 + 当时的策略/参数/标的/区间
- 随时翻旧账，对比「同一个策略上次 AI 怎么说」
- 每条带「→ 去回测（带参数）」一键复现当时场景

## 工程细节

- **思考型模型**（GLM-5.x / DeepSeek-R1 等）思考链计入 token 预算导致正文空白时，显式拦截并给出可操作提示
- 模型慢：读超时可调，后台任务不受 HTTP 超时限制
- 解读内容一律标注「AI 生成，仅供参考，不构成投资建议」

## API 方式

```bash
# 查看当前配置 + Provider 预设
curl "http://localhost:8000/api/v1/llm/config"

# 提交解读任务（后台执行）
curl -X POST "http://localhost:8000/api/v1/llm/chat/async" \
  -H "Content-Type: application/json" \
  -d '{"prompt": "解读这份回测报告：..."}'

# 轮询任务结果
curl "http://localhost:8000/api/v1/llm/chat/tasks/<task_id>"

# 解读历史
curl "http://localhost:8000/api/v1/llm/history"
```
