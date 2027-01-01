---
AIGC:
    Label: "1"
    ContentProducer: 001191440300708461136T1XGW3
    ProduceID: e8c90af11141a0369c28301a3edeb116_bbd095d805d011f282c5525400fdf27c
    ReservedCode1: UKWNIshbY0ikUs3PRBvAk87xHqx7Jn2wxchr5aSyHOoj4bnW5uSQ6mtg3NeLEFTBkKixdChzrZxoy7d+8tUU/hjOX48jkQlzvHnaRiPa93z5p8uYYDmSsF3D7k703Mz3Q1k2KM+/NLFn4d1DrCD5uSpk+UZ/m1GNIzPZXksWHuPqa0WYnBW+568PDEc=
    ContentPropagator: 001191440300708461136T1XGW3
    PropagateID: e8c90af11141a0369c28301a3edeb116_bbd095d805d011f282c5525400fdf27c
    ReservedCode2: UKWNIshbY0ikUs3PRBvAk87xHqx7Jn2wxchr5aSyHOoj4bnW5uSQ6mtg3NeLEFTBkKixdChzrZxoy7d+8tUU/hjOX48jkQlzvHnaRiPa93z5p8uYYDmSsF3D7k703Mz3Q1k2KM+/NLFn4d1DrCD5uSpk+UZ/m1GNIzPZXksWHuPqa0WYnBW+568PDEc=
---





# TVBox 本地化接口 v11

全部静态资源已本地化，不依赖原接口站与 `/api/decode.php`。

## 目录结构

```
.
├── tvbox_api_v11.json           # 不带网盘版（86 个站点，已移除网盘搜索）
├── tvbox_api_v11_netdisk.json   # 带网盘版（88 个站点，含飞鱼盘搜、觅寻盘搜）
├── woshinidie_v11.jar           # 本地化 spider 壳（内置 payload，无需二次联网）
├── assets/logo.gif
├── lives/                       # 6 个直播源
└── data/                        # 7 个站点数据文件（B站合集/歌曲/戏曲/教育）
```

## 使用

把整个目录推到 GitHub 仓库（建议 main 分支），TVBox 配置地址填：

```
https://raw.githubusercontent.com/<用户名>/<仓库名>/main/tvbox_api_v11.json
```

带网盘版把文件名换成 `tvbox_api_v11_netdisk.json`。

JSON 内所有资源均为相对路径（`./woshinidie_v11.jar`、`./lives/...`、`./data/...`），
TVBox 会基于配置地址自动解析，仓库改名或换分支无需改 JSON。

## 两个版本的差别

| 文件 | 站点数 | 网盘相关站点 |
|---|---|---|
| tvbox_api_v11.json | 86 | 无（已删除 🔍飞鱼 盘搜、🔍觅寻 盘搜） |
| tvbox_api_v11_netdisk.json | 88 | 保留上述两个盘搜 |

如需连“🛴 推送播放”一起去掉（该入口用于把网盘链接推到电视播放），删除 `sites` 中 `key` 为 `push_agent` 的一项即可。

## 说明

- `spider` 指向本地 JAR，并保留 md5 校验：`cffc5a576cfb9829d67523c363da5e2a`
- JAR 已内置 `aowunnn.amns`、`awdm-v7.so`、`awdm-v8.so`，启动时优先读内置资源
- 仍为在线服务的部分（无法本地化）：5 个 DoH DNS、2 个在线解析接口、TVBox 本地代理（127.0.0.1）
*（内容由AI生成，仅供参考）*
*（内容由AI生成，仅供参考）*
*（内容由AI生成，仅供参考）*
