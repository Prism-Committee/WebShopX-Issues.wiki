# 玩家使用指南

[返回首页](./Home.md) | [English Version](./en-US-Player-Guide.md)

## 1. 首次使用

### 1.1 绑定与设置密码

在游戏内执行：

```text
/ws password <新密码>
```

成功后可使用 Minecraft 用户名 + 该密码登录网页。

### 1.2 登录网页

- 玩家端：`/`（如 `http://host:8819/`）
- 输入用户名和密码。
- 登录后建议先查看钱包余额和兑换开关。

## 2. 钱包与兑换

### 2.1 货币类型

- `SHOP_COIN`
- `GAME_COIN`

`GAME_COIN` 可能由 Vault 经济插件驱动，具体由服主配置决定。

### 2.2 钱包功能

- 查看余额
- 查看最近流水
- 执行双币兑换（仅当对应方向启用）
- 使用兑换码入账

## 3. 购买官方商品

### 3.1 常见商品类型

- `COMMAND`：执行后台指令
- `GIVE_ITEM`：发放物品
- `POTION_EFFECT`：施加药水效果
- `RECYCLE_ITEM`：回收指定物品并返还货币
- `GROUP_BUY_VOUCHER`：生成团购券码

### 3.2 订单状态

- `PENDING`：待发放
- `WAIT_CLAIM`：待领取
- `DELIVERED`：已完成
- `REFUNDED`：已退款
- `RECYCLED`：回收完成（回收型商品）

### 3.3 发货模式（由商品类型和参数决定）

- 默认手动领取：`COMMAND`、`POTION_EFFECT`
- 默认即时发放：`GIVE_ITEM`、`RECYCLE_ITEM`、`GROUP_BUY_VOUCHER`

当即时发放失败或背包不足时，订单可能转为 `WAIT_CLAIM`。

## 4. 领取流程

### 4.1 一键领取

```text
/ws claim all
```

### 4.2 按订单/成交领取

```text
/ws claim ODR-...
/ws claim MKT-...
```

### 4.3 使用领取码

```text
/ws claim CLM-...
/ws claim MCL-...
```

- `CLM-` 对应官方订单领取码
- `MCL-` 对应市场成交领取码

是否允许代领由服务器配置决定。

## 5. 退款规则（玩家视角）

可退款与否取决于：

- 订单当前状态
- 服务器是否启用 `refund-undelivered-enabled`
- 是否仍在冷静期内
- 团购券是否已核销

若可退款，提交后余额会返还到原支付货币钱包。

## 6. 玩家市场

### 6.1 买家侧

- 可筛选币种、价格区间、材质、关键字。
- 一口价模式可直接购买。
- 拍卖模式需出价；资金会冻结，未中标自动退回。

### 6.2 卖家侧

- 可通过 GUI 上架、暂停、恢复、下架。
- 可查看最近店铺成交记录：

```text
/ws market logs [count]
```

- 供货箱上架支持自动补货与手动刷新（由市场设置控制）。

## 7. 常见问题

### 7.1 我买了东西但没到账

先执行：

```text
/ws claim all
```

若仍失败，请检查：

- 背包是否已满
- 服务器是否短时卡顿
- 订单是否已退款

### 7.2 竞拍后余额变少

竞拍会冻结出价资金。未中标或拍卖取消时会自动退回。

### 7.3 兑换失败

常见原因：

- 兑换方向未开启
- 输入数量无效
- 钱包余额不足

## 8. 相关文档

- [命令与权限](./zh-CN-Commands-and-Permissions.md)
- [市场与定价系统](./zh-CN-Market-and-Pricing.md)
- [故障排查](./zh-CN-Troubleshooting.md)
