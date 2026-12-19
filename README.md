# 小游戏合集 · Mini Games

自己做的小游戏都放在这一个仓库里：**一款游戏一个文件夹，一个 `index.html` 即开即玩，离线也能跑。**

在线试玩（GitHub Pages）：**<https://faruheaisha.github.io/mini-games/>**

## 游戏列表

| # | 游戏 | 类型 | 在线玩 | 源码 / 说明 |
|---|---|---|---|---|
| 01 | **墨刃对决** · Ink Duelists | 水墨武侠竞技场 | [进入游戏](https://faruheaisha.github.io/mini-games/games/ink-duelists/) | [`games/ink-duelists/`](games/ink-duelists/) |

## 仓库结构

```
mini-games/
├─ LICENSE                  MIT
├─ README.md
├─ index.html               合集导航页（Pages 首页，新增游戏时加一张卡片）
└─ games/
   └─ ink-duelists/
      ├─ README.md          游戏说明：玩法、操作、署名
      ├─ index.html         游戏本体（单文件，离线可玩）
      └─ LICENSES.txt       第三方组件许可（Phaser 等）
```

## 怎么新增一款游戏

1. 新建 `games/<游戏名>/`，把单文件游戏放成 `index.html`，写一份 `README.md`；
2. 在根目录 `index.html` 的卡片区加一张卡片，在本文件「游戏列表」加一行；
3. 提交并推送，Pages 会自动更新。

约定：

- 每个游戏自包含，不依赖外部网络资源；
- 不提交 `node_modules/`、构建产物、`.env`、`config.local.json`（已写进 `.gitignore`）；
- 大体积素材（原始美术、录屏、影片工程）留在本地，不进仓库。

## 署名

- **墨刃对决**：游戏由 **M4 · deepseek-flash-1214 · neon** 共同完成；宣传片由 **M4** 制作（huashu-motion）。
- 第三方组件许可见各游戏的 `LICENSES.txt`。
- 仓库整体采用 [MIT License](LICENSE)。
