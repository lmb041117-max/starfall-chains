# Build Notes（开发说明，非会话记录）

本文件是诚实的开发过程说明，**不是** agent 会话 transcript，也不冒充 transcript。
平台要求的真实会话日志（带时间戳与 usage 数据）由提交方另行处理。

## 设计决策
- 赛道差异化：结合三消关卡策划经验，把「手牌对决」与「三连消除连锁」融合——
  落子位置决定引爆范围，坠落补位产生连锁，难度梯度体现在关卡血量与 AI 出手次数。
- 棋盘 6×4、预置 15 张牌：保证开局即有可凑的三连机会，避免死局；补位概率 0.85 留出空格供落子。
- 星卡为万能牌（出现率手牌 7% / 补位 5%），费用随点数增长，能量每回合 +4 形成节奏约束。
- AI 用一层贪心评估（模拟每个落点的引爆总点数），第 1 关 45% 概率降智，给新手留胜机。

## 实现
- 单文件 game/index.html（约 24KB），原生 DOM 渲染 + CSS 动画，WebAudio 合成音效，无外部资源。
- 种子 RNG（mulberry32 变体）保证截图与对局可复现；?shot= 参数定格标题/对局/胜/负四种真实渲染状态。
- main.ts 采用官方 kit starter 的交付逻辑（复制 game/ 与 screenshots/、buildDossier 写 dossier.json），
  仅替换文件头注释；vendor/makefun-game.ts 从官方 kit 原样复制，未做任何改动。
- LICENSE 为官方 starter 的 MIT 文本（含 SPDX-License-Identifier: MIT）。

## 验证
- 无头 Chromium 真实渲染截图 4 张（标题/对局/胜利/败北），存 screenshots/。
- main.ts 本地运行生成 dossier.json 并校验可重复运行。
