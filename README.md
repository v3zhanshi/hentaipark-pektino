# HentaiPark — Pektino 站点插件

X（Twitter）成人视频排行榜站点 [Pektino](https://pektino.com/zh-CN) 的 HentaiPark 插件源码。

## 文件

| 文件 | 说明 |
|---|---|
| `pektino.js` | 站点插件（key `pektino`，v0.0.4） |
| `index.json` | HentaiPark 站点仓库索引（可用「站点管理 → 添加站点」填仓库地址） |

## 在 HentaiPark 中安装

- **站点仓库地址**（「站点管理 → 添加站点」粘贴）：
  `https://raw.githubusercontent.com/v3zhanshi/hentaipark-pektino/main/index.json`
- **脚本直链**（同样在「添加站点」粘贴）：
  `https://raw.githubusercontent.com/v3zhanshi/hentaipark-pektino/main/pektino.js`
- 或者把 `pektino.js` 下载到手机，用「站点管理 → 文件」本地安装。

## 镜像（raw 打不开时用）

- 仓库索引：`https://cdn.jsdelivr.net/gh/v3zhanshi/hentaipark-pektino@main/index.json`
- 脚本直链：`https://cdn.jsdelivr.net/gh/v3zhanshi/hentaipark-pektino@main/pektino.js`

- v0.0.4 起 `network.mode` 为 `browser`：API 请求走应用内 WebView 的浏览器 TLS（`network.origin = https://pektino.com`）；`media` 仍为 native MP4 播放（带 `Referer: https://x.com/`）。

## SHA-256

`pektino.js`: `a6a10ce20f5b784401f0cb7ffded1914e06223e963a54f9e966db494bbb83b0d`

## 功能

- 排行榜与分类均支持 **时长筛选**（全部 / 0-5分钟 / 5-15分钟 / 15-30分钟 / 30分钟-1小时 / 1小时以上）和 **按时长排序**（对应站点 `min_time` / `max_time` / `sort=time`）。

排行榜（每日/每周/每月/总榜/飙升/宝藏发掘/随机 × 最多点赞/最多观看/最新发布）、标签分类、标签搜索、详情（标签、相关作品）、MP4 原画播放、只读评论。

## 注意

播放与浏览需能访问 pektino.com 与 video.twimg.com（需要代理）。客户端建议 HentaiPark Windows v0.18.x+ / Android v0.18.x+（Windows v0.17.5 存在站点页列表不显示的已知问题，v0.18.1 已修复；播放需插件 v0.0.4 的 Referer 处理）。