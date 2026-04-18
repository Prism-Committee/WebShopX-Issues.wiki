# 开发与构建

[返回首页](./Home.md) | [English Version](./en-US-Development-and-Build.md)

## 1. 开发环境

- JDK：21
- 构建工具：Gradle Wrapper（仓库自带）
- 目标 API：Paper 1.20.6

## 2. 常用构建命令

```bash
./gradlew build
./gradlew shadowJar
./gradlew obfuscatedJar
./gradlew releaseObfuscated
```

说明：

- `shadowJar`：默认可运行插件包（含运行时依赖）。
- `obfuscatedJar`：先混淆插件类再打包。
- `releaseObfuscated`：输出稳定命名的发布包。

## 3. 版本号覆盖

可通过 Gradle 属性覆盖版本：

```bash
./gradlew shadowJar -Pver=1.0.6
./gradlew shadowJar -Psnapshot=true
./gradlew shadowJar obfuscatedJar -Pver=1.0.6 -Psnapshot=true
```

## 4. 测试与质量检查

### 4.1 单元测试

```bash
./gradlew test
```

当前测试目录：`src/test/java/com/webshopx`

### 4.2 代码检查

- Checkstyle
- SpotBugs（含 FindSecBugs）

可执行：

```bash
./gradlew check
```

## 5. 项目结构

- `src/main/java/com/webshopx`：核心业务与 API
- `src/main/resources/config.yml`：默认配置
- `src/main/resources/plugin.yml`：插件元数据与命令
- `src/main/resources/web`：内置前端资源
- `src/test/java/com/webshopx`：测试代码

## 6. 核心开发入口

- 插件启动：`WebShopPlugin`
- HTTP 路由：`EmbeddedWebServer`
- 数据库结构：`SchemaManager`
- 市场业务：`MarketService`
- 订单业务：`OrderService`
- 发货业务：`DeliveryService`

## 7. 新增 API 的建议流程

1. 在 `EmbeddedWebServer` 注册新路由。
2. 在对应 Service 层实现事务逻辑。
3. 若涉及持久化，更新 `SchemaManager` 迁移逻辑。
4. 补充权限校验（普通用户/管理员/超管）。
5. 增加必要测试与文档更新。

## 8. 新增商品/市场算法

### 商品

- 扩展 `ProductService.ProductType`
- 更新下单与发货处理分支（`OrderService` / `DeliveryService`）
- 更新后台 upsert 校验

### 动态价格/拍卖

- 扩展 `MarketAlgorithmRegistry`
- 更新前端算法参数输入与展示
- 增加回归测试（价格演化与边界）

## 9. 发布建议

1. 先在测试服跑完整链路：
   - 登录
   - 购买
   - 发货
   - 退款
   - 市场交易与竞拍
2. 验证数据库迁移在历史数据上可执行。
3. 发布前更新 wiki 文档与变更记录。

## 10. 相关文档

- [安装与部署](./zh-CN-Installation-and-Deployment.md)
- [配置参考](./zh-CN-Configuration-Reference.md)
- [API 参考](./zh-CN-API-Reference.md)
