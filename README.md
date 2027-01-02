# TVBox 接口（v12 全本地化版）

原接口 `http://www.2525666.xyz/tv` 的完整本地化版本，所有静态资源已下载到本仓库，不再依赖原作者服务器。

## 目录结构

```
.
├── tvbox_api_v12.json            # 主接口（88 个站点）
├── tvbox_api_v12_netdisk.json    # 同 tvbox_api_v12.json
├── ysc.json                      # 同 tvbox_api_v12.json
├── yingshicang.json              # 同 tvbox_api_v12.json
├── woshinidie_v12.jar            # 本地化爬虫 JAR（已内置 payload）
├── assets/
│   └── logo.gif
├── lives/
│   ├── kimentanm_iptv.m3u
│   ├── zonghe_iptv.m3u
│   ├── huyayqk.m3u
│   ├── douyuyqk.m3u
│   ├── bililive.m3u
│   └── yylunbo.m3u
└── data/
    ├── bili_heji.aowu
    ├── bili_gequ.aowu
    ├── bili_xiqu.aowu
    ├── bili_ser.gz
    ├── bili_xxue.gz
    ├── bili_czong.aowu
    └── bili_gzong.gz
```

## 订阅地址

- `https://raw.githubusercontent.com/apei583/fn/main/tvbox_api_v12.json`
- `https://raw.githubusercontent.com/apei583/fn/main/tvbox_api_v12_netdisk.json`
- `https://raw.githubusercontent.com/apei583/fn/main/ysc.json`
- `https://raw.githubusercontent.com/apei583/fn/main/yingshicang.json`

四个 JSON 内容完全一致，均为原接口完整 88 站，未删除任何站点或网盘资源。

## 本地化说明

| 项目 | 原接口 | 本地化后 |
|---|---|---|
| spider | 网易 nos 上的 `.png;md5;88c8030a...` | `./woshinidie_v12.jar;md5;5ce65e67541fa4a5e7693bdac3dacf06` |
| logo | `https://file.icve.com.cn/...gif` | `./assets/logo.gif` |
| 直播源 | `sub.ottiptv.cc` 等在线 m3u | `./lives/*.m3u` |
| 站点数据 | 网易 nos / icve / waimaimingtang | `./data/*` |
| 外层 url | 网易 PNG 隐写镜像 | 置空 |

仍保留的在线服务（运行时依赖，无法静态本地化）：

- DoH：阿里、腾讯、360、Cloudflare、Google
- 在线解析：`free.maccms.xyz`、`jx.77flv.cc`
- 本地代理：`127.0.0.1:9978`（壁纸）、`127.0.0.1:2525`（弹幕）

## JAR 说明

`woshinidie_v12.jar` 基于原壳 JAR（MD5 `88c8030abe7a46650902622c5538d09d`）改造：

- 原壳启动时会联网从 `9763.kstore.vip` / `xn--nsr30b.cc` 下载 payload（`aowunnn.amns` + `awdm-v7.so` + `awdm-v8.so`）
- 改造后优先从 JAR 内 `assets/` 读取，缺失时才走原远程兜底
- 内置 payload 与原线上 payload 完全一致（MD5 `28961fbf738d895ac674227b103b585a`）
- 类数 125、方法数 183，与原壳一致

注意：`aowunnn.amns` 为加密主体，由 `awdm-v7/v8.so` 解密，本地化只消除启动阶段的远程下载依赖，不代表核心逻辑可审计。

## 站点说明

- 站点总数 88，与原接口一致
- 网盘相关站点 3 个：`PanHj`（花卷 4K）、`PSfish`（飞鱼盘搜）、`PSdju`（觅寻盘搜）
- JAR 内另有 9 个网盘类由配置中心/资源中心按需加载

## 更新记录

- v12：基于 2027-01-02 线上接口重新抓取并本地化，直播源与站点数据同步更新
- v11：首次全量本地化