# Onchain Smart Money Radar Skill

一个可分享的 Codex / Agent Skill，用于生成 HyperX / Hyperliquid 链上聪明钱仓位雷达日报。

## 安装方式

把 Skill 主文件复制到目标工作区：

```text
.agents/skills/onchain-smart-money-radar/SKILL.md
```

如需复用当前抓取和日报生成逻辑，也复制脚本：

```text
work/onchain_smart_money_radar/scripts/generate_radar.py
```

然后在目标工作区请求：

```text
更新链上聪明钱仓位雷达
```

## 仓库内容

- `.agents/skills/onchain-smart-money-radar/SKILL.md`：可安装的 Skill 主文件。
- `work/onchain_smart_money_radar/scripts/generate_radar.py`：当前可运行的日报生成脚本。
- `results/onchain_smart_money_radar_daily.md`：最新日报示例输出。
- `ONCHAIN_SMART_MONEY_RADAR_SKILL_MANIFEST.md`：打包说明。

## 主要能力

- 抓取 HyperX / Hyperliquid trader 页面。
- 解析钱包权益、杠杆、累计 PnL、当前持仓、近期交易、TWAP 笔数和风险标签。
- 汇总拥挤多头 / 空头、标的名义仓位、加减仓节奏、高风险钱包和今日监控动作。
- 输出完整 Markdown 日报：`results/onchain_smart_money_radar_daily.md`。

## 固定边界

该报告仅作为链上仓位、情绪、风险辅助信号，不作为跟单或投资建议。

使用时应区分：

- 单钱包信号
- 多钱包共识
- 拥挤交易
- 高杠杆清算风险
- 高频账户热度信号

避免把链上仓位直接解释成买卖建议。
