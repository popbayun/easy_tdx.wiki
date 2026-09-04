# CLI 使用指南

`easy-tdx` 安装后自动注册为命令行工具。默认输出 JSON，适合管道处理和 AI Agent 调用。

## 全局选项

- `--table`：表格输出（代替默认 JSON）
- `--output csv`：CSV 输出
- `--count N`：返回条数
- `--help`：查看命令帮助

## 基础命令

### ping — 服务器测速

```bash
easy-tdx ping
```

列出所有通达信行情服务器及其延迟。首次使用建议先跑一下，确认网络通了。

### version — 版本号

```bash
easy-tdx version
```

## 行情命令

### kline — K 线

```bash
easy-tdx kline <市场> <代码> [--count N] [--period 周期] [--adjust 复权] [--table]
```

参数：
- `市场`：`SH`（上海）、`SZ`（深圳）
- `代码`：6 位股票代码，如 `600519`
- `--period`：`DAILY`（默认）、`5MIN`、`15MIN`、`30MIN`、`60MIN`、`WEEKLY`、`MONTHLY`
- `--adjust`：`NONE`（默认）、`QFQ`（前复权）、`HFQ`（后复权）

示例：

```bash
easy-tdx kline SZ 000001 --count 30 --table
easy-tdx kline SH 600519 --period 5MIN --adjust QFQ
```

### quote — 实时报价

```bash
easy-tdx quote "SZ 000001,SH 600519" --table
```

用逗号分隔多个股票，一次最多 80 只。

### quote-list — 市场分类报价

```bash
easy-tdx quote-list <分类> [--count N] [--sort 排序字段] [--order ASC|DESC] [--table]
```

分类：`A`（全A）、`SH`（沪A）、`SZ`（深A）、`KCB`（科创板）、`CYB`（创业板）

排序字段：`CHANGE_PCT`（涨幅，默认）、`TOTAL_AMOUNT`（成交额）、`TURNOVER_RATE`（换手率）等

```bash
easy-tdx quote-list A --count 20 --table
easy-tdx quote-list KCB --sort TOTAL_AMOUNT --order ASC
```

## 分时 / 成交

### tick — 分时图

```bash
easy-tdx tick SZ 000001 --table              # 今日分时
easy-tdx tick SH 600519 --days 5             # 最近5天
easy-tdx tick SZ 000001 --date 20250115      # 指定日期
```

### transaction — 逐笔成交

```bash
easy-tdx transaction SZ 000001 --count 100 --table
easy-tdx transaction SH 600519 --date 20250115
```

## 板块命令

```bash
easy-tdx board-list --type GN --table                    # 概念板块
easy-tdx board-list --type HY --count 200                # 行业板块
easy-tdx board-members 881001 --table                    # 板块成分股
easy-tdx belong-board SZ 000001 --table                  # 个股所属板块
easy-tdx board-summary 881001 --table                    # 板块汇总
easy-tdx board-summary 881001 --members --table          # 含成分股明细
easy-tdx board-ranking --type HY --top 10 --table        # 行业排行
easy-tdx board-ranking --type GN --sort-by amount        # 概念板块按成交额排行
easy-tdx board-change-ranking --type GN --days 10 --table # 板块 N 日涨跌幅排行（可 --date 指定截止日）
```

板块类型（`--type`）：`HY`（行业一级）、`HY2`（行业二级）、`GN`（概念）、`FG`（风格）、`DQ`（地区）

## 资金 / 监控

```bash
easy-tdx capital-flow SH 600519 --table     # 资金流向
easy-tdx auction SZ 000001 --table          # 集合竞价
easy-tdx unusual SH --count 100 --table     # 市场异动
easy-tdx market-stat --table                # 全市场涨跌统计
easy-tdx server-info --table                # 服务器交易时段
easy-tdx symbol-info SZ 000001 --table      # 个股特征快照
```

## 技术指标

```bash
easy-tdx indicator-list --table                                # 列出所有指标
easy-tdx indicator MACD -m SH -c 600519 --table                # MACD
easy-tdx indicator KDJ,RSI,BOLL -m SH -c 600519 --count 10    # 多指标
easy-tdx indicator MACD -m SH -c 600519 --params SHORT=10,LONG=22  # 自定义参数
easy-tdx indicator MACD -m SH -c 600519 --period 5MIN          # 分钟线指标
```

详见 [[技术指标]]。

## 缠论分析

基于缠论理论的技术分析，计算管道：`K 线合并 → 分型识别 → 笔 → 中枢 → 线段 → 买卖点 → 背驰`。

```bash
easy-tdx chanlun SZ 000001 --table
easy-tdx chanlun SH 600519 --adjust QFQ --table
easy-tdx chanlun SZ 000001 --period 30MIN
```

参数：
- `市场`：`SH`、`SZ`
- `代码`：6 位股票代码
- `--period`：`DAILY`（默认）、`5MIN`、`15MIN`、`30MIN`、`60MIN`、`WEEKLY`、`MONTHLY`
- `--count`：K 线数量，默认 800
- `--adjust`：复权方式，`NONE`（默认）、`QFQ`、`HFQ`
- `--table`：表格输出（默认 JSON）

详见 [[缠论分析]]。


## 回测引擎

### backtest — 单策略回测

```bash
easy-tdx backtest SZ 300308 --strategy-file strategies/expma_cross.py --count 2000 --cash 1000000 --adjust QFQ --table
```

参数：

- `--strategy-file`：策略 Python 文件路径
- `--cash`：初始资金（默认 100000）
- `--commission`：手续费率（默认 0.0003）
- `--count`：K 线数量
- `--adjust`：复权方式
- `--period`：K 线周期
- `--slippage`：滑点（元/股，推荐 0.01 贴近实盘）
- `--combo-strategies`：多因子策略文件（逗号分隔）
- `--combo-mode`：信号合并模式（AND / MAJORITY / OR）
- `--wf` / `--wf-windows N`：Walk-Forward 样本外验证
- `--evaluate`：一条龙评估（WF + 体检 + 评分 + 评级 + 基准对比）
- `--table`：表格输出

输出绩效报告包含 **25 项指标**：总收益率、年化收益、最大回撤、夏普比率、索提诺、卡玛、胜率、盈亏比、SQN、Ulcer、VaR/CVaR 等。详见 [[回测引擎]]。

### optimize / strategies — 参数寻优

```bash
easy-tdx strategies                                   # 列出内置策略注册表（54 个）
easy-tdx optimize SZ 000001 --strategy ma_cross       # 单策略预设网格寻优
easy-tdx optimize SZ 000001 --all --workers 4 --table # 一键寻优全部内置策略并排名
```

### formula — 通达信公式（计算 / 选股 / 回测）

```bash
easy-tdx formula compute SH 600519 --formula "金叉: CROSS(MA(C,5), MA(C,20));"
easy-tdx formula screen --symbols SH:600519,SZ:000001 --formula "金叉: CROSS(MA(C,5), MA(C,20));"
easy-tdx formula backtest SH 600519 --file my_formula.txt
```

命名布尔输出自动成为买卖信号；30+ 白名单函数向量化求值，无未来数据。

### warehouse — 本地 K 线仓库（DuckDB，需 `easy-tdx[warehouse]`）

```bash
easy-tdx warehouse sync --symbols SH:600519,SZ:000001   # 首次全量，此后只补尾部
easy-tdx warehouse query SH 600519 --count 30           # 默认忽略未收盘的临时 bar
easy-tdx warehouse stats                                # 各标的行数 / 数据范围
easy-tdx warehouse check                                # 缺口 / 除权跳变 / 新鲜度体检
```


详见 [[回测引擎]]。

### run-all — 全策略批量对比

一行命令跑完 strategies/ 下所有策略并排名：

```bash
easy-tdx run-all SZ 300308 --count 2000 --cash 1000000 --adjust QFQ
easy-tdx run-all SZ 300308 --combo 2 --combo-mode MAJORITY
easy-tdx run-all SZ 300308 --count 2000 --cash 1000000 --adjust QFQ --show
easy-tdx run-all SZ 300308 --strategies-dir my_strategies/
```

也可使用 `run_all_strategies.py` 脚本（功能相同）。详见 [[回测引擎]]。

## 策略选股扫描

用策略扫描全市场找出触发买入信号的股票，再做历史回测排名。纯离线数据。

### screen scan — 信号扫描

```bash
easy-tdx screen scan --strategy strategies/rsi_reversal.py --output signals.json
easy-tdx screen scan --strategy strategies/macd_cross.py --universe sz --output signals.json
easy-tdx screen scan --strategy strategies/bollinger_breakout.py --universe my_stocks.txt --output signals.json
```

### screen rank — 回测排名

```bash
easy-tdx screen rank --from signals.json --sort sharpe --top 20 --table
easy-tdx screen rank --from signals.json --sort max_drawdown --sort-reverse --table
easy-tdx screen scan --strategy strategies/rsi_reversal.py | easy-tdx screen rank --from - --table
easy-tdx screen rank --from signals.json --sort sharpe --top 10 --table --names
```

### screen strength — 强势股排名

按 5/20/60 日涨幅加权合成强势分，纯离线数据：

```bash
easy-tdx screen strength --preset steady --top 50 --table      # 稳健（默认，波动率惩罚）
easy-tdx screen strength --preset breakout --top 20 --names --table  # 近期妖股爆发
easy-tdx screen strength --preset balanced --top 30 --table    # 三周期均衡
```

详见 [[策略选股扫描]]。

## 财务 / 公告 / 持仓排名

```bash
easy-tdx f10 600519 --table                  # 财报三表（新浪：lrb 利润表 / fzb 资产负债表 / llb 现金流量表）
easy-tdx finance-info SH 600519 --table      # 最新财务快照（通达信协议，30+ 项单期指标）
easy-tdx company-info SH 600519              # F10 板块目录；加板块名读正文，如 "公司概况"
easy-tdx announcement 688017 --table         # 巨潮公告检索（可 --download N 下载 PDF）
easy-tdx ccpm IF --table                     # 中金所成交持仓排名（--date 指定日，--refresh 强制重抓）
easy-tdx fund-flow SH 600519                 # 历史资金流向（CLI 暂未实现）
```

## Web 服务

```bash
easy-tdx serve                        # 启动行情终端 + 回测工作台（需 easy-tdx[web]）
easy-tdx serve --port 8080 --no-open-browser
```

详见 [[WebUI-使用指南]]。

## 扩展市场

```bash
easy-tdx ex markets                                        # 列出可用市场
easy-tdx ex kline HK_MAIN_BOARD 00700 --count 30 --table  # 港股K线
easy-tdx ex kline US_STOCK AAPL --table                    # 美股K线
easy-tdx ex quote US_STOCK TSLA --table                    # 美股报价
```

详见 [[扩展市场]]。

## 离线数据

```bash
easy-tdx offline home                                # 检测通达信安装目录
easy-tdx offline daily SH 600000 --count 10 --table  # A股日线
easy-tdx offline min SZ 000001 --type lc5 --table    # 分钟线
easy-tdx offline sync-daily SZ 000001                # 同步单只股票日线
easy-tdx offline sync-all                            # 一键同步沪深全市场
```

详见 [[离线数据读取]]。
