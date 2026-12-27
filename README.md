# 险途逃生 · The Way Out

[直接试玩](https://qqlivewangus-family.github.io/game/)　·　[离线下载](https://qqlivewangus-family.github.io/game/download.html)　·　[四章离线包](https://github.com/qqlivewangus-family/game/releases/download/v0.11.5/Xiantu.zip)　·　[制作复盘](PLAYBOOK.md)　·　[Codex 交接](AGENTS.md)

一名探险家、一张残缺的拓片和一支失联的探险队。赶在洪水漫过石门之前，登上观日台。从那里开始，一路追查队员们留下的线索。

<img src="./play-qr.png" alt="扫码直接试玩险途逃生" width="182">

## 竖屏游玩

点标题下的「选章」切换目的地。上划跳跃，下划滑行，左右划换道。电脑也可以用方向键。每章可以单独练习，雨林另有无尽模式。

| 章节 | 逃生目标 |
| --- | --- |
| 洪峰之前 | 穿过雨林，冲上观日台避开山洪 |
| 金字塔惊变 | 借天光冲出墓道，穿过沙海抵达营地 |
| 雪崩之下 | 冲下雪脊，赶在雪崩前抵达岩肩 |
| 都市密件 | 带走运单，越过摩天楼顶，从东塔消防梯脱险 |

## 离线游玩

用系统浏览器下载 ZIP，在文件管理器中完整解压。用浏览器打开 `Start.html`，保留同级的 `Data` 文件夹。也可以单独[保存小入口](https://github.com/qqlivewangus-family/game/releases/download/v0.11.5/Start.html)，打开后选择原 ZIP。手机微信内请直接打开[在线入口](https://qqlivewangus-family.github.io/game/)，避免在聊天附件里解压或打开大 HTML 文件。

电脑也可以下载[单文件版本](https://github.com/qqlivewangus-family/game/releases/download/v0.11.5/Xiantu.html)。建议使用支持 WebGL 2 的新版浏览器。成绩保存在本机浏览器，在线与离线进度各自独立。

## 把制作经验带到新项目

[项目复盘](PLAYBOOK.md)记录了四章如何从样片走到可玩版本，也保留了一次撤回候选的经过。[开工与验收模板](.agents/skills/mobile-game-production/references/templates.md)用另一个玩法示范如何复用。

```sh
git clone https://github.com/qqlivewangus-family/game.git
cd game
```

用 Codex 打开刚拉取的 `game` 目录，直接发给新会话这句话。

> 请读 AGENTS.md 和 PLAYBOOK.md，使用 $mobile-game-production。先说清这份仓库能直接复用什么，再为我的新游戏选择一个最能验证手感的操作，写出成功、失误和重试三条验收路径。先出方案，保留当前试玩版。

也可以直接阅读[技能文件](.agents/skills/mobile-game-production/SKILL.md)。只想带走方法时，复制整个 `.agents/skills/mobile-game-production/` 到新项目的对应位置即可。[Codex 技能说明](https://developers.openai.com/codex/skills/)

游戏版本 v0.11.5。仓库的 `main` 分支包含制作经验和网页成品，`index.html` 按需加载四章。原始建模文件、各章开发源码及打包环境未包含在内。
