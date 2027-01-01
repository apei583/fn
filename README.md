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
├── tvbox_api_v11.json           # 不带网盘版（85 个站点）
├── tvbox_api_v11_netdisk.json   # 带网盘版（88 个站点）
├── ysc.json                     # 同不带网盘版（85 个站点）
├── yingshicang.json             # 同不带网盘版（85 个站点）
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

判定依据：反编译 JAR 的 classes.dex，取出全部 `csp_*Amns` 类，按类名识别网盘类（`My115`、`My123`、`MyBaidu`、`MyQuark`、`MyTianyi`、`MyUc`、`Myali`、`MyGuangya`、`MyLocal`、`Panku`、`Panl`、`Panta`、`PanHj`、`PSrb`、`PSfish`、`PSdju`），再与 JSON 的 `sites` 逐条比对。

| 文件 | 站点数 | 网盘相关站点 |
|---|---|---|
| tvbox_api_v11.json / ysc.json / yingshicang.json | 85 | 无 |
| tvbox_api_v11_netdisk.json | 88 | 保留全部 |

不带网盘版删除的 3 个站点：

| key | 名称 | 对应类 |
|---|---|---|
| PanHj | 💎 花卷 4K | PanHjAmns（网盘类） |
| PSfish | 🔍 飞鱼 盘搜 | PSfishAmns（网盘搜索） |
| PSdju | 🔍 觅寻 盘搜 | PSdjuAmns（网盘搜索） |

JAR 内另有 9 个网盘类（My115、My123、MyBaidu、MyQuark、MyTianyi、MyUc、Myali、MyGuangya、MyLocal）未被 JSON 直接引用，由「⚙️ 配置中心」「📂 资源中心」在运行时按需加载。若要求彻底无网盘，需再删除 `key` 为 `MyConfig`、`MyAll`、`push_agent` 的三项。

## 说明

- `spider` 指向本地 JAR，并保留 md5 校验：`cffc5a576cfb9829d67523c363da5e2a`
- JAR 已内置 `aowunnn.amns`、`awdm-v7.so`、`awdm-v8.so`，启动时优先读内置资源
- 仍为在线服务的部分（无法本地化）：5 个 DoH DNS、2 个在线解析接口、TVBox 本地代理（127.0.0.1）
*（内容由AI生成，仅供参考）*
*（内容由AI生成，仅供参考）*
*（内容由AI生成，仅供参考）*
