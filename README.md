# surge-modules

My Surge modules.

## Modules

### SideStore 本地回环 (sidestore-loopback.sgmodule)

让 Surge 接管 SideStore 的本地隧道（10.7.0.1 回环反射，Surge 官方手册的 On-Device Developer Services 方案）。装上后 SideStore 安装应用、续签不再需要单独开 LocalDevVPN，Surge 开着就能用。

Install in Surge: 配置 → 模块 → 安装模块 → 从 URL 安装，粘贴：

```
https://raw.githubusercontent.com/yztutu/surge-modules/main/sidestore-loopback.sgmodule
```

### SideStore 续签直连 (sidestore-direct.sgmodule)

SideStore 安装应用、续签时，苹果签名与账号服务器走直连，不绕代理节点，避免签名失败和账号登录地乱跳。

Install in Surge: 配置 → 模块 → 安装模块 → 从 URL 安装，粘贴：

```
https://raw.githubusercontent.com/yztutu/surge-modules/main/sidestore-direct.sgmodule
```
