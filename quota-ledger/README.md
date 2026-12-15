# Quota Ledger · AI 平台额度账本

中文：同时用即梦、可灵、通义万相、LibTV……每个平台的积分/灵感值都记不清：赠送的哪天过期、订阅的还剩多少、上周生成到底花了多少、余额为什么对不上。Quota Ledger 把额度当账来记——每一笔到账是一个**批次**（来源、到账日、到期日），每次支出按 **FIFO 先扣最早过期的批次**，过期自动结算作废，任何时候都能对账：批次剩余 = 入账 − 支出 − 作废。比只做提醒的 expiry-radar 深一档：它记的是账，不只是闹钟。

English: Juggling credits across AI platforms (Jimeng, Kling, Tongyi, LibTV…) means losing track of what expires when, what you spent, and why balances never add up. Quota Ledger treats credits as accounting: every grant is a **batch** (source, granted date, expiry date), spending deducts **FIFO from the soonest-expiring batch first**, expired leftovers are written off, and every platform reconciles at a glance: batch remainder = income − expense − write-offs. A ledger, not just a reminder.

## 功能 / Features

- **多平台账户**：每平台独立单位（积分/灵感值/点…）、余额、批次进度条、最近到期日、对账状态（✓ 对平 / 差额警告）
- **批次管理**：赠送 / 订阅 / 购买 / 其他四种来源，到账日与到期日，快捷到期（今天/明天/7 天/30 天/无到期日）
- **记账流水**：入账、支出、过期作废三类；支出流水附 FIFO 扣减明细（扣了哪批、扣后余多少）；删流水自动冲销回原批次
- **FIFO 扣减模拟**：支出前实时预览扣减顺序与扣后余额，余额不足直接拦下并报差额
- **到期预警视图**：已过期/今天、明天、7 天内、7 天后、无到期日五档分组（提前一天用、当天过期当天用完）
- **一键结算过期**：把已过期仍有余额的批次批量作废并记流水，算清浪费率
- **月度统计**：按月入账/支出/作废/净变化、近 6 个月分组柱状图（纯 Canvas 手绘）、支出分类占比环形图（纯 SVG）、各平台余额条
- **导入导出**：JSON 全量备份/恢复；流水 CSV 导出（带 BOM，Excel 直接开）与导入
- **搜索筛选**：总览搜平台；流水按关键词、平台、类型、日期区间筛选并实时汇总
- **键盘快捷键**：`1–4` 切视图，`p` 新平台，`n` 入账，`s` 支出，`/` 搜索，`e` 导出，`?` 帮助
- **本地持久化**：localStorage，零依赖、零联网，单文件双击打开；内置示例数据可一键载入体验

- **Multi-platform accounts** with per-platform units, batch progress bars, nearest expiry, and reconciliation status
- **Batches** tagged gift / subscription / purchase / other, with granted & expiry dates and quick-expiry presets
- **Ledger** of income, expense, and write-off entries; expenses carry their FIFO allocation breakdown; deleting an entry reverses it into the original batches
- **FIFO simulation** before you spend: preview deduction order and post-spend balance; insufficient balance is blocked with the shortfall
- **Expiry warning view** grouped overdue/today, tomorrow, within 7 days, later, no expiry
- **One-click expiry sweep** writing off expired remainders and tracking your waste rate
- **Monthly stats**: income/expense/write-off/net, 6-month grouped bar chart (hand-drawn Canvas), expense-category donut (hand-drawn SVG), per-platform balance bars
- **Import/export**: full JSON backup/restore; ledger CSV export (BOM for Excel) and import
- **Search & filters** for platforms and ledger (keyword, platform, type, date range) with live totals
- **Keyboard shortcuts**: `1–4` views, `p` platform, `n` income batch, `s` spend, `/` search, `e` export, `?` help
- **Local-only**: localStorage persistence, zero dependencies, zero network, one file; built-in demo data

## 用法 / Usage

浏览器打开 `index.html` 即可。先点「载入示例数据」看效果，或「＋ 平台」建自己的账户，再「＋ 入账批次」把各平台现有额度按到期日分批录入，之后每次生成记一笔支出即可。

Open `index.html` in a browser. Try "载入示例数据" (load demo data), or create a platform, enter your current credits as batches split by expiry date, then log each generation as an expense.

### CSV 导入格式 / CSV import format

```csv
date,platform,type,amount,category,note,expires
2026-12-15,即梦,income,44,赠送,每日赠送,2026-12-16
2026-12-15,即梦,expense,12,视频生成,Seedance 抽卡,
```

`type` 取 `income` / `expense` / `expire`；平台不存在时自动创建；支出按 FIFO 扣减，余额不足的行跳过并计数汇报。

`type` is `income` / `expense` / `expire`; unknown platforms are created automatically; expenses deduct FIFO and rows exceeding the balance are skipped and reported.

## 与 expiry-radar 的区别 / vs. expiry-radar

expiry-radar 只回答「哪笔额度快过期了」；quota-ledger 回答「我每个平台还剩多少、是怎么花掉的、浪费了多少、账对不对得上」。前者是雷达，后者是账本。

expiry-radar answers "what's about to expire"; quota-ledger answers "what do I have left, where did it go, how much did I waste, and does it reconcile".

MIT License.
