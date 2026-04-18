# WebShopX 概览

[返回首页](./Home.md) | [English Version](./en-US-Overview.md)

## 项目定位

WebShopX 是一个面向 Paper / Spigot 服务器的 Web 商店插件，目标是把以下能力合并到同一套系统中：

- 官方商城（B2C）
- 玩家市场（C2C）
- 双币钱包与兑换
- 订单、发货、手动领取、退款
- 管理后台与审计

你不需要额外维护一个独立前端工程。插件自带玩家端与后台页面，也支持静态资源外置托管。

## 核心能力

### 官方商城

- 支持商品类型：
  - `COMMAND`
  - `GIVE_ITEM`
  - `POTION_EFFECT`
  - `RECYCLE_ITEM`
  - `GROUP_BUY_VOUCHER`
- 支持上下架时间、库存、单用户限购。
- 支持动态价格算法（适用于 `GIVE_ITEM` / `RECYCLE_ITEM`）。

### 玩家市场

- 玩家可创建普通上架与供货箱上架。
- 支持一口价交易（`DIRECT`）和拍卖交易（`AUCTION`）。
- 支持动态定价、竞拍、自动补货、自动结算。
- 支持市场手续费与税率配置。

### 钱包与经济

- 双币体系：`SHOP_COIN` 与 `GAME_COIN`。
- 支持双向兑换，按配置汇率执行。
- 可选接入 Vault，将 `GAME_COIN` 映射到现有经济插件。

### 发货与领取

- 支持指令发货、物品发货、药水效果发货。
- 自动发货失败时会转入 `WAIT_CLAIM`，玩家可用 `/ws claim` 手动领取。
- 提供可分享领取码（由配置控制是否允许代领）。

### 管理后台

- 管理员登录与权限分组。
- 商品、订单、兑换码、市场、用户管理。
- 管理员操作审计日志。
- 支持超级管理员管理其他管理员权限模板。

## 运行模式

`webshop.server-mode` 提供两种运行方式：

- `internal`
  - 插件同时提供 API 和静态网页。
  - 适合快速部署与测试。
- `external`
  - 插件提供 API，静态网页导出到插件目录后由 Nginx/CDN 托管。
  - 适合生产环境。

## 架构速览

主要模块（源码路径在 `WebShopX/src/main/java/com/webshopx`）：

- `WebShopPlugin`：插件入口，负责初始化服务与定时任务。
- `EmbeddedWebServer`：HTTP API 与静态文件服务。
- `AuthService`：账号、密码、会话。
- `WalletService`：钱包、流水、兑换、Vault 对接。
- `ProductService`：官方商品模型与动态价格。
- `OrderService`：官方订单、退款、团购券。
- `MarketService`：玩家市场、竞拍、补货、结算。
- `DeliveryService`：发货队列与领取流程。
- `AdminService` / `AdminAuditService`：后台权限与审计。
- `SchemaManager`：数据库建表与迁移。

## 状态模型（高频概念）

### 官方订单状态

- `PENDING`
- `WAIT_CLAIM`
- `DELIVERED`
- `REFUNDED`
- `RECYCLED`

### 市场成交状态

- `PENDING`
- `WAIT_CLAIM`
- `DELIVERED`
- `REFUNDED`

### 市场上架状态

- `ACTIVE`
- `PAUSED`
- `SOLD`
- `UNLISTED`

## 继续阅读

- [安装与部署](./zh-CN-Installation-and-Deployment.md)
- [配置参考](./zh-CN-Configuration-Reference.md)
- [命令与权限](./zh-CN-Commands-and-Permissions.md)
- [玩家使用指南](./zh-CN-Player-Guide.md)
- [市场与定价系统](./zh-CN-Market-and-Pricing.md)
- [后台管理指南](./zh-CN-Admin-Guide.md)
- [API 参考](./zh-CN-API-Reference.md)
- [数据库结构](./zh-CN-Database-Schema.md)
- [故障排查](./zh-CN-Troubleshooting.md)
- [开发与构建](./zh-CN-Development-and-Build.md)
