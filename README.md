# surge-modules

自用 Surge 模块合集。模块在 Surge 里从 URL 安装：配置 → 模块 → 安装模块 → 从 URL 安装，粘贴对应链接即可。

## 本机回环类（三选一，不要同时开）

### 万能本机回环 (loopback-universal.sgmodule)

让 Surge 接管 10.7.0.1 本机回环：Poki、SideStore、Swipt 等需要回环的 App 都不用再单独开 LocalDevVPN，Surge 开增强模式即可。开了这个，下面的专用回环模块就不用再开。

```
https://raw.githubusercontent.com/yztutu/surge-modules/main/loopback-universal.sgmodule
```

### SideStore 本地回环 (sidestore-loopback.sgmodule)

让 Surge 接管 SideStore 的本地隧道（10.7.0.1 回环反射，Surge 官方手册的 On-Device Developer Services 方案）。装上后 SideStore 安装应用、续签不再需要单独开 LocalDevVPN，Surge 开着就能用。

```
https://raw.githubusercontent.com/yztutu/surge-modules/main/sidestore-loopback.sgmodule
```

### Roam Control 本机回环 (roam-loopback.sgmodule)

让 Surge 接管 Roam Control 用的 LocalDevVPN 本机隧道：10.7.0.1 回环反射，配对连接不用再单独开 LocalDevVPN，Surge 开增强模式即可。内容与万能回环相同，两者只能开一个。

```
https://raw.githubusercontent.com/yztutu/surge-modules/main/roam-loopback.sgmodule
```

## SideStore 续签直连 (sidestore-direct.sgmodule)

SideStore 安装应用、续签时，苹果签名与账号服务器走直连，不绕代理节点，避免签名失败和账号登录地乱跳。

```
https://raw.githubusercontent.com/yztutu/surge-modules/main/sidestore-direct.sgmodule
```

## 去广告（二选一）

### 去广告 · 国内App+通用 (home-dns-adblock.sgmodule)

内置大厂广告/埋点规则（字节/腾讯/阿里/百度/快手）+ 红果/番茄/抖音等国内 App 广告域名（abclq/home-dns-adblock 精确+上游名单）+ anti-AD 通用去广告名单，全部 REJECT，名单由 Surge 自动更新。名单走 CDN 镜像源。

### 去广告 · 国内App+通用 v2 (home-dns-adblock2.sgmodule)

与上面规则相同，名单改走 GitHub 原始源。两个版本二选一开即可。

直播插播、朋友圈广告、已缓存广告拦不住，属域名层拦截的固有边界。

```
https://raw.githubusercontent.com/yztutu/surge-modules/main/home-dns-adblock.sgmodule
https://raw.githubusercontent.com/yztutu/surge-modules/main/home-dns-adblock2.sgmodule
```

## 规则集（不是模块，加到配置的 [Rule] 里用）

### naver.list

Naver / CHZZK 直播与 Naver Game 的域名清单：核心站、流媒体 CDN、游戏与聊天服务。作为 RULE-SET 引用，策略按自己的线路安排。

### chzzk-la.list

CHZZK 直播视频 CDN 的四个域名（nvelop-livecloud.pstatic.net、livecloud.akamaized.net、livecloud-thumb.akamaized.net、ex-nlive-streaming.navercdn.com）。电信去韩国的路径会成串丢包、把播放卡住，这四个域名单独钉到洛杉矶线路（CN2 路径干净）。用法：作为 RULE-SET 引用、策略选洛杉矶节点，并放在 naver.list 那条规则的上面。
