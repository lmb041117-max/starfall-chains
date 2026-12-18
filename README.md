[![make.fun](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000)
![rank](https://make.fun/badge/best-card-game-20261218-0000/lmb041117-max/starfall-chains/rank.svg)
![reward](https://make.fun/badge/best-card-game-20261218-0000/lmb041117-max/starfall-chains/reward.svg)

# 星澜连锁 · Starfall Chains

原创浏览器卡牌对决游戏：把手牌打进与 AI 对手共享的 6×4 棋盘，同元素连成 3 个以上即引爆，
爆炸后卡牌坠落补位、再连再爆，连锁倍率（×2、×3…）翻倍伤害。先把对手血量打空者胜，闯关推进。

## 玩法
- 点击（或按数字键 1–5）选一张手牌，再点击棋盘空格落子；卡牌左上角是点数、右上角是能量费用。
- 炎🔥 / 澜💧 / 雷⚡ / 森🌿 四元素，紫色星⭐是万能牌，可与任意元素相连。
- 引爆伤害 = 被爆卡牌点数之和 × 连锁倍率；每回合能量 +4（上限 10），可花 2 能量换一手牌。
- 点「结束回合」（或空格）后 AI 对手「夜枭大师」行动，它会挑能引爆的位置落子；关卡越高血越厚、出手越狠。
- 胜负结算屏展示关卡、得分、最高连锁与回合数，胜利进入下一关。

## 技术
- 单文件 `game/index.html`：内嵌 CSS/JS，零依赖、零网络请求，桌面 Chrome 双击即玩，离线可用。
- WebAudio 合成音效（选牌/落子/爆炸/胜负），星空背景 Canvas 动画，卡牌翻转与爆炸动画。
- 种子随机数：`?seed=` 可复现对局；`?shot=start|play|win|lose` 为截图定格状态（真实渲染）。
- 仓库根 `main.ts`（Node 22 标准库）把 `game/` 与 `screenshots/` 复制到输出目录，
  并用官方 kit 的 `vendor/makefun-game.ts`（原样复制）`buildDossier` 写 `dossier.json`。

## 运行
- 直接用浏览器打开 `game/index.html`。
- 生成 dossier：`mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts`

## 许可
MIT（见 LICENSE）。游戏名称、玩法、美术与声音均为原创。
