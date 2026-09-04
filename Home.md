# easy-tdx Wiki

通达信 TCP 行情协议的 Python 客户端 + A 股量化工具箱。一个包搞定行情、指标、回测、选股、AI 解读：完全免费、无需注册、无需 API Key、纯开源（MIT）。

## 它能做什么

- **实时行情**：批量报价、分时图、逐笔成交、集合竞价、市场异动、全市场涨跌统计
- **历史数据**：K 线（日/周/月/分钟，支持前复权/后复权）、财务三表、通达信 F10、巨潮公告、中金所持仓排名
- **板块分析**：行业/概念板块列表、成分股、资金流向、涨跌排行、N 日区间涨幅，以及**板块总览聚合接口**（一次取全部板块 + 多周期涨幅 + 领涨股）
- **技术指标**：34 个内置指标（MACD、KDJ、RSI、BOLL、捉妖大师、30日乖离率信号……），支持自定义参数与分钟线
- **缠论分析**：笔、中枢、线段、买卖点、背驰，支持多级别联立
- **回测引擎**：内置 54 个策略，25 项绩效指标，S/A/B/C/D 评级，Walk-Forward 样本外验证，一条龙评估，参数寻优，多标的/多策略组合，策略选股全市场扫描，通达信公式直接回测
- **行情终端 Web UI**：`easy-tdx serve` 一条命令，市场看板 / 行业总览 / 概念总览 / 自选行情 / 龙头池 / 期货持仓排名 / 回测工作台 / AI 解读，详见 [[WebUI-使用指南]]
- **AI 解读**：配置你自己的模型（9 家 Provider），一键把回测报告变成大白话，详见 [[AI-解读]]
- **扩展市场**：港股主板/创业板、美股、国内期货
- **离线读取**：直接从本地通达信安装目录解析数据文件，不需要网络；也能反向写入同步
- **CLI 工具**：`easy-tdx` 命令行，默认输出 JSON，方便接入 AI Agent

## 30 秒上手

```bash
pip install easy-tdx
easy-tdx ping                                   # 服务器测速
easy-tdx kline SH 600519 --count 10 --table     # K 线
easy-tdx serve                                  # 行情终端 + 回测工作台
```

Python 里这样用：

```python
from easy_tdx import MacClient, Market

with MacClient.from_best_host() as c:
    df = c.get_stock_kline(Market.SH, "600519", count=10)
    print(df)
```

## 文档目录

| 页面 | 内容 |
|------|------|
| [[安装与快速开始]] | 安装方式（pip / EXE）、环境要求、第一个请求 |
| [[WebUI-使用指南]] | 行情终端 + 回测工作台：全部页面怎么用 |
| [[AI-解读]] | 配置自己的模型，一键解读回测报告 |
| [[CLI-使用指南]] | 所有命令行命令的用法和示例 |
| [[Python-API-参考]] | 所有客户端类和方法的详细说明 |
| [[示例集]] | 50+ 可运行示例，按功能分类 |
| [[技术指标]] | 34 个指标的用法、参数、输出列 |
| [[缠论分析]] | 缠论技术分析：笔/中枢/线段/买卖点/背驰 |
| [[回测引擎]] | 单策略/批量对比/多因子组合/WF 与评估/自定义策略编写 |
| [[策略选股扫描]] | 全市场信号扫描 + 回测排名 + 强势股排名 |
| [[扩展市场]] | 港股、美股、期货行情接入 |
| [[离线数据读取]] | 离线数据读取 + 写入同步 |
| [[协议与架构]] | 通达信 TCP 协议细节、代码结构 |
| [[常见问题]] | 常见报错和解决方案 |
| [[参考文档]] | 仓库内全部深度文档导航（上手手册/策略开发/量化指南/API 字段） |

## 深度文档（仓库内）

| 文档 | 适合谁 |
|------|--------|
| [回测系统完全上手手册](https://github.com/handsomejustin/easy_tdx/blob/main/docs/回测系统完全上手手册.html) | **零基础首选**：13 章图文，从装软件到看懂评级、25 项指标、AI 解读 |
| [回测策略开发手册 docs/backtest_usage.md](https://github.com/handsomejustin/easy_tdx/blob/main/docs/backtest_usage.md) | 要写自定义策略的开发者：`init()/next()`、行情访问、订单模拟、完整 API |
| [量化指南 docs/quantitative-guide.md](https://github.com/handsomejustin/easy_tdx/blob/main/docs/quantitative-guide.md) | 因子研究 / 组合管理 / 高级回测（滑点、执行仿真、归因） |
| [API 字段参考 docs/api_reference.md](https://github.com/handsomejustin/easy_tdx/blob/main/docs/api_reference.md) | Web API 每个字段的精确含义 |
| [examples/ 示例目录](https://github.com/handsomejustin/easy_tdx/tree/main/examples) | 按功能分类的可运行脚本（含 `20_cli/cli_examples.sh` 一百余条 CLI 示例） |

## 相关链接

- [GitHub 仓库](https://github.com/handsomejustin/easy_tdx)
- [PyPI](https://pypi.org/project/easy-tdx/)
- [Releases（Windows EXE 下载）](https://github.com/handsomejustin/easy_tdx/releases)
- [更新日志 CHANGELOG](https://github.com/handsomejustin/easy_tdx/blob/main/CHANGELOG.md)
- [问题反馈](https://github.com/handsomejustin/easy_tdx/issues)
