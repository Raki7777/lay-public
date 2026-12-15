# Neon Abyss · 霓虹深渊

> 深海霓虹题材 Canvas 生存射击游戏。纯前端、单文件、零依赖，双击 `index.html` 即可游玩。
>
> A deep-sea neon Canvas survival shooter. Pure front-end, single file, zero dependencies — just open `index.html`.

## 玩法 / How to play

在发光的海沟里驾驶小潜艇，抵御一波波深海猎手。波次越深（深度 = 波次 × 100m），敌人越多越强；每 5 波出现一只深渊巨兽 Boss。活得越久、连击越高，分数越高。

Pilot a mini-sub in a glowing trench and survive escalating waves of deep-sea hunters. Every 5th wave brings a leviathan boss. Longer survival and higher combos mean a higher score.

## 功能 / Features

- **多关卡 / 波次递进**：无限波次，敌人数、血量、速度随波次递增，每 5 波 Boss 战，波次间回血奖励。
- **敌人 AI（4 种）**：
  - 水母 Chaser — 追踪/追击（带摆动轨迹）
  - 鱿鱼 Shooter — 巡逻走位、保持距离、瞄准射击
  - 灯笼鱼 Dasher — 潜伏 → 蓄力预警（虚线）→ 突进
  - 重甲蟹 Brute / 深渊巨兽 Boss — 高血量坦克，Boss 360° 弹幕
- **玩家技能（带冷却 UI）**：Shift 冲刺（无敌帧）、E 护盾（耗能量）、Q 大招「深渊新星」（范围伤害 + 击退 + 清弹）。
- **道具掉落**：❤ 治疗 / ⚡ 能量 / 🔥 速射 / 💎 宝石，带磁吸拾取与限时消失。
- **生命 / 分数 / 连击系统**：连击 3 秒窗口、分数倍率、最高连击结算，低血量红屏警告。
- **暂停 / 重开 / 游戏结束结算**：结算面板含分数、波次、击毁、最高连击、存活时间。
- **最高分**：`localStorage` 持久化（`neonAbyssBest`），破纪录提示。
- **键盘 + 鼠标 + 触摸双操作**：WASD/方向键移动、鼠标瞄准射击、空格自动索敌；触摸虚拟摇杆 + 射击/技能按钮。
- **WebAudio 音效**：程序合成射击、爆炸、拾取、技能、波次音效，可静音（M 键，状态持久化）。
- **粒子与氛围动画**：爆炸粒子、气泡、浮游生物、光柱、海床珊瑚辉光、屏幕震动、受伤闪烁。
- **难度选择**：简单 / 普通 / 深渊，影响敌人血量、速度、数量、伤害与分数倍率。

## 操作 / Controls

| 操作 | 键盘/鼠标 | 触摸 |
| --- | --- | --- |
| 移动 Move | WASD / 方向键 | 左侧虚拟摇杆 |
| 射击 Fire | 鼠标按住瞄准 / 空格（自动索敌） | 「射击」按钮（自动索敌） |
| 冲刺 Dash | Shift / K | 「冲刺」按钮 |
| 护盾 Shield | E / L（耗 15 能量） | 「护盾」按钮 |
| 大招 Ultimate | Q / U（耗 50 能量） | 「大招」按钮 |
| 暂停 Pause | P / Esc | 右上角 ⏸ |
| 重开 Restart | R | 右上角 ↻ |
| 静音 Mute | M | 右上角 🔊 |

## 运行 / Run

直接用浏览器打开 `index.html` 即可，无需服务器、无需构建、无任何外部资源。

Open `index.html` in any modern browser. No server, build step, or external assets required.

```bash
# 可选：本地静态服务器 / optional local server
python3 -m http.server 8000
# then visit http://localhost:8000
```

## 技术 / Tech

- HTML5 Canvas 2D（960×540 逻辑分辨率，自适应缩放）
- Vanilla JavaScript（无框架、无依赖）
- WebAudio API 程序合成音效
- `localStorage` 保存最高分与静音状态

## 文件 / Files

```
neon-abyss/
├── index.html   # 游戏本体（HTML + CSS + JS 单文件）
├── README.md    # 本文件
└── LICENSE      # MIT
```

## License

[MIT](LICENSE)
