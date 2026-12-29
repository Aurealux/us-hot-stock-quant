# us-hot-stock-quant

US hot-stock short-term momentum paper trading system with current-price forward simulation and risk controls.

## 美股短线热门模拟盘（第六盘）

与现有五盘单独比较，起始资金 **1000 美元**，只做前向模拟，**不下真实订单**。

### 规则
- 标的（5只流动性热门股，等权）：IONQ、USAR、RGTI、ASTS、CRWV
- 首跑投入 90% 仓位、留 10% 现金，每只约 180 美元
- 止损 **-5%**、止盈 **+10%**（相对买入价，触发后卖出转现金）
- 手续费 0.05%
- 只用当前行情（Stooq，Yahoo 备用），不用历史数据回测冒充
- GitHub Actions 每 15 分钟尝试运行（实际间隔可能更长，以 state.json 时间为准），手动也可触发
- state.json 记录现金/持仓/净值/回撤/heartbeat/data_quality（FRESH/DELAYED/STALE/SESSION_CLOSED）；休市或数据过期不交易，净值为暂定
- auto_order.py 为占位模块，LIVE_TRADING 默认 false，即使设 true 本版本也拒绝真实下单

### 风险
热门股波动极大，涨完追入容易大幅回撤；5只集中持仓、止损在稀疏采样下可能跳空越过。模拟结果不代表实盘收益，不构成投资建议。盈亏都如实记录，与五盘一起排名时标注数据时间与质量。
