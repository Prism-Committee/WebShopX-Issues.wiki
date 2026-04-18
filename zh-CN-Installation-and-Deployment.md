# 安装与部署

[返回首页](./Home.md) | [English Version](./en-US-Installation-and-Deployment.md)

## 环境要求

- Java：`21`
- 服务端：`Paper 1.20.6+`（兼容 Spigot）
- 数据库：MariaDB / MySQL
- 可选依赖：Vault（用于 `GAME_COIN` 对接）

## 获取插件

### 方式 1：本地构建

在 `WebShopX` 目录执行：

```bash
./gradlew shadowJar
```

输出文件位于 `build/libs/`。

### 方式 2：发布构建（含混淆）

```bash
./gradlew obfuscatedJar
./gradlew releaseObfuscated
```

常见产物：

- `WebShopX-<version>.jar`
- `WebShopX-<version>-obf.jar`
- `WebShopX-release-obf.jar`

## 首次部署流程

1. 将插件 jar 放入服务器 `plugins/` 目录。
2. 启动服务器一次，生成默认配置。
3. 编辑 `plugins/WebShopX/config.yml`，至少修改 `database.*`。
4. 重启服务器。
5. 玩家在游戏内执行：

```text
/ws password <新密码>
```

6. 打开玩家端页面：

```text
http://<host>:8819/
```

7. 打开后台页面：

```text
http://<host>:8819/admin.html
```

## 关键首启注意事项

### 默认数据库占位会阻止启动

默认值为：

- `database.host: 127.0.0.1`
- `database.schema: webshop`
- `database.username: webshop`
- `database.password: change_me`

如果保持占位值，插件会拒绝正常启动。

### 默认管理员引导账号

`webshop.admin-bootstrap` 默认启用，初始账号：

- 用户名：`admin`
- 密码：`admin123456`

生产环境务必立即修改或关闭该配置。

## 运行模式选择

### `internal`（默认）

- 插件同时提供 API 与静态网页。
- 适合快速上线和测试。

### `external`

- 插件只提供 API。
- 静态文件导出到 `plugins/WebShopX/<static-root>/`（默认 `web`）。
- 可配合 Nginx/CDN 反代。

建议在 `external` 下设置：

- `webshop.api-base-url`
- 反向代理 HTTPS
- 合理的缓存与访问控制

## 生产环境安全清单

- 修改数据库账号密码，限制数据库访问来源。
- 关闭或重置 `admin-bootstrap` 默认管理员。
- 通过 Nginx / CDN 提供 HTTPS。
- 仅开放必要端口（默认 8819）。
- 定期备份数据库与 `plugins/WebShopX` 数据目录。
- 监控日志目录（`webshop.logging.directory`）。

## 反向代理建议（external 模式）

- 将前端静态资源目录指向导出的 `web` 目录。
- 将 `/api/` 转发到插件服务地址。
- 透传 `X-Forwarded-For`，便于审计记录来源 IP。

## 升级建议

1. 升级前备份数据库。
2. 停服替换 jar。
3. 启服后观察 `SchemaManager` 自动迁移日志。
4. 验证以下关键功能：
   - 登录与会话
   - 下单与退款
   - 市场购买/竞拍
   - 管理后台登录与权限

## 相关文档

- [配置参考](./zh-CN-Configuration-Reference.md)
- [命令与权限](./zh-CN-Commands-and-Permissions.md)
- [故障排查](./zh-CN-Troubleshooting.md)
