# 《险途逃生》仓库交接

这里包含四章手机网页游戏的可运行发布物，以及一套可迁移的制作经验。原始关卡工程、建模源件、分轨和打包工具另行维护。本仓库可以复玩、定位问题、复用工作方法。

## 按任务取用

- 复盘项目或接手新游戏，先看 [PLAYBOOK.md](PLAYBOOK.md)。使用 [.agents/skills/mobile-game-production/SKILL.md](.agents/skills/mobile-game-production/SKILL.md) 里的方法，按需取用[工作模板](.agents/skills/mobile-game-production/references/templates.md)。把本例的时长、团队规模和工具选择与新项目的实际约束分开。
- 试玩从 [index.html](index.html) 对应的站点根路径进入。优先用[线上入口](https://qqlivewangus-family.github.io/game/)或本机静态预览。打开地址时附加 `#01`、`#02`、`#03` 或 `#04` 可指定初始章节。首页「选章」可以连续切换。
- 摸清目录时先看文件名和大小。章节 HTML 内嵌大量资源，仅读取必要片段。不要把整个文件贴入上下文。若任务需要改玩法或重做模型，先确认有没有相应源工程。独立实验与正在发布的文件分开存放。

## 核对与交接

本作以手机竖屏为准。用 390 × 844 和一款小屏走实际入口，按改动覆盖选章、首次操作、失败重试、暂停与声音恢复。说明版本、入口、操作、可见差异、证据和未测项。浏览器模拟与手机实测分列。

`main` 对应公开试玩。只改文档时，保留游戏文件、二维码和离线下载链接。以 v0.11.5 为例，在有该标签的完整克隆中可运行下列命令核对游戏文件。若以后已更新游戏版本，选用对应标签。

```sh
git status --short --branch
git diff --exit-code v0.11.5 -- '*.html' '*.webp' play-qr.png
```

在另一款游戏里复用时，可单独带走 `.agents/skills/mobile-game-production/`，保留目标项目自己的约定。此处的项目记录不代表新环境已配置同样的工具或拥有相同权限。
