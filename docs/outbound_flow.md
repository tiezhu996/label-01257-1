# 出库单完整流转分析

> 本文档基于代码静态分析，梳理仓库管理系统中**出库单**从创建到离库的完整流转过程，重点说明状态机、库存扣减时机以及前后端权限分工。

---

## 1. 整体流转图

```mermaid
stateDiagram-v2
    [*] --> 草稿_0 : 创建出库单 (create)
    草稿_0 --> 待审核_1 : 提交 (submit)
    草稿_0 --> 草稿_0 : 编辑 (update)
    草稿_0 --> 已取消_5 : 取消 (cancel)

    待审核_1 --> 已审核_2 : 审核通过 (audit, approved=true)
    待审核_1 --> 已取消_5 : 审核拒绝 (audit, approved=false)
    待审核_1 --> 已取消_5 : 取消 (cancel)

    已审核_2 --> 已出库_4 : 确认出库 (confirm) ★ 此处扣减库存
    已审核_2 --> 已取消_5 : 取消 (cancel)

    拣货中_3 --> 已出库_4 : 确认出库 (confirm) ★ 此处扣减库存
    拣货中_3 --> 已取消_5 : 取消 (cancel)

    已出库_4 --> [*] : 终态 (不可取消)
    已取消_5 --> [*] : 终态
```

### 状态码定义

定义见 [OutboundOrder.java](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0608/label-01257-代码理解-1/Summer/backend/src/main/java/com/wms/entity/OutboundOrder.java#L65-L67)：

| status | 含义   | 可执行操作                          |
| ------ | ------ | ----------------------------------- |
| 0      | 草稿   | 编辑、提交、取消                    |
| 1      | 待审核 | 审核（通过/拒绝）、取消             |
| 2      | 已审核 | 确认出库、取消                      |
| 3      | 拣货中 | 确认出库、取消（代码中无明确转入路径） |
| 4      | 已出库 | 终态，不可操作                      |
| 5      | 已取消 | 终态                                |

> **说明**：拣货中（3）状态在 `confirmOutbound` 中被允许进入确认逻辑（`status != 2 && status != 3`），但当前代码中**没有显式从其他状态切换到 3 的入口**，属于预留状态。

---

## 2. 分步流程说明

### 步骤 1：创建出库单（草稿）

- 前端入口：[outbound/index.vue](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0608/label-01257-代码理解-1/Summer/frontend-admin/src/views/stock/outbound/index.vue#L341-L352) `handleSave` → `createOutbound`
- API：`POST /api/outbound`
- 后端处理：[OutboundServiceImpl.createOrder](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0608/label-01257-代码理解-1/Summer/backend/src/main/java/com/wms/service/impl/OutboundServiceImpl.java#L52-L88)
  - 生成唯一单号：`OUT + yyyyMMddHHmmss + 雪花ID片段`
  - **强制设置 `status = 0`（草稿）**
  - 计算 `totalQuantity` 总计划数量，`actualQuantity = 0`
  - 写入 `wms_outbound_order` 主表 + `wms_outbound_order_item` 明细表（事务）
- **此阶段不锁定、不扣减库存**

### 步骤 2：提交（草稿 → 待审核）

- 前端：[handleSubmitOrder](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0608/label-01257-代码理解-1/Summer/frontend-admin/src/views/stock/outbound/index.vue#L266-L270)
- API：`POST /api/outbound/{id}/submit`
- 后端：[submitOrder](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0608/label-01257-代码理解-1/Summer/backend/src/main/java/com/wms/service/impl/OutboundServiceImpl.java#L129-L141)
  - 校验：必须为 `status == 0`
  - 更新 `status = 1`
- **依然不扣减库存**

### 步骤 3：审核（待审核 → 已审核 / 已取消）

- 前端：[handleAudit](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0608/label-01257-代码理解-1/Summer/frontend-admin/src/views/stock/outbound/index.vue#L271-L275) 通过 `ElMessageBox` 区分通过/拒绝
- API：`POST /api/outbound/{id}/audit`，body: `{ approved: boolean, auditorName: string }`
- 后端：[auditOrder](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0608/label-01257-代码理解-1/Summer/backend/src/main/java/com/wms/service/impl/OutboundServiceImpl.java#L143-L157)
  - 校验：必须为 `status == 1`
  - 通过：`status = 2`；拒绝：`status = 5`
  - 记录审核人 `auditorName`、审核时间 `auditTime`

### 步骤 4：确认出库（已审核/拣货中 → 已出库）★关键

- 前端：[handleConfirm](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0608/label-01257-代码理解-1/Summer/frontend-admin/src/views/stock/outbound/index.vue#L276-L280)
- API：`POST /api/outbound/{id}/confirm`
- 后端：[confirmOutbound](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0608/label-01257-代码理解-1/Summer/backend/src/main/java/com/wms/service/impl/OutboundServiceImpl.java#L159-L208)（带事务 `@Transactional`）
  - 校验：必须为 `status == 2 || status == 3`
  - 遍历明细：
    1. 若明细 `actualQuantity` 为空或 0，回填为 `planQuantity`
    2. 累加得到订单实际出库总量 `totalActual`
    3. **执行库存扣减**（详见第 3 节）
  - 更新 `actualQuantity`、`status = 4`、`outboundTime = now()`

### 步骤 5：取消（任意非已出库状态 → 已取消）

- 后端：[cancelOrder](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0608/label-01257-代码理解-1/Summer/backend/src/main/java/com/wms/service/impl/OutboundServiceImpl.java#L210-L222)
- 校验：`status != 4`（已出库不可取消）
- 直接置 `status = 5`
- ⚠️ 注意：**当前实现没有针对已扣减库存的回滚**——但因库存扣减仅在确认出库时（同时进入终态 4），所以正常路径下不会出现"已扣减又取消"的情况。

---

## 3. 库存扣减规则（重点）

### 3.1 扣减时机

唯一的库存扣减位置在 [confirmOutbound](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0608/label-01257-代码理解-1/Summer/backend/src/main/java/com/wms/service/impl/OutboundServiceImpl.java#L181-L200)，即**确认出库时一次性扣减**。

也就是说：

- 创建、提交、审核阶段，**库存完全不动**
- 确认出库前一刻才查询并扣减库存
- 没有"预占/锁定库存"的中间状态（`Inventory.lockedQty` 字段定义在 [Inventory.java](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0608/label-01257-代码理解-1/Summer/backend/src/main/java/com/wms/entity/Inventory.java#L73-L77) 但出库流程未使用）

### 3.2 库存匹配策略（FIFO 简化版）

```sql
SELECT * FROM wms_inventory
WHERE product_id = ?
  AND warehouse_id = ?
  AND (batch_no = ? OR batch_no IS NULL)   -- 仅当出库明细指定批次时
  AND available_qty > 0
ORDER BY create_time ASC
LIMIT 1
```

按**最早入库时间**取一条可用库存记录。

### 3.3 扣减执行

```java
inventory.quantity      -= item.actualQuantity;
inventory.availableQty  -= item.actualQuantity;
inventoryMapper.updateById(inventory);
```

- 同步扣减 `quantity`（总库存）和 `availableQty`（可用库存）
- 不修改 `lockedQty`

### 3.4 库存不足处理

满足以下任一条件即抛出 `BusinessException("商品 X 库存不足")`，由 `@Transactional(rollbackFor = Exception.class)` 触发整体事务回滚：

- 查询不到任何符合条件的库存记录
- 单条库存的 `availableQty < item.actualQuantity`

### 3.5 已知风险与边界

| 风险 | 说明 |
| ---- | ---- |
| 库存仅取一条 | `LIMIT 1`，若该条不足直接报错；不会自动跨批次/跨货架拼凑 |
| 缺少行锁 | 高并发下两笔并发出库可能扣减同一条库存（典型超卖） |
| 拣货状态 3 形同虚设 | 没有 set status=3 的入口，但 confirm 允许从 3 进入 |
| 取消已审核单不释放库存 | 因为审核态本就没扣减，所以无需释放；但若未来引入 `lockedQty` 预占机制需补充释放逻辑 |

---

## 4. 前后端权限分工

### 4.1 总体策略

系统采用 **JWT + 基于权限码（permission code）** 的鉴权体系：

- **前端**：路由级守卫 + 按钮级 `v-permission` 指令，做"可见性/可达性"控制
- **后端**：Spring Security 过滤器链做认证；`@EnableGlobalMethodSecurity(prePostEnabled = true)` 启用方法级注解能力（基础设施已就位）

### 4.2 后端：认证 & 鉴权

#### 认证

- 配置：[SecurityConfig.java](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0608/label-01257-代码理解-1/Summer/backend/src/main/java/com/wms/config/SecurityConfig.java#L52-L84)
- 仅 `/api/auth/login`、`/api/auth/register`、Swagger 等路径放行；其余 `anyRequest().authenticated()`
- 通过 `JwtAuthenticationFilter` 在 `UsernamePasswordAuthenticationFilter` 之前完成 JWT 解析与 SecurityContext 注入
- Session 策略：`STATELESS`

#### 出库接口鉴权现状

[OutboundController.java](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0608/label-01257-代码理解-1/Summer/backend/src/main/java/com/wms/controller/OutboundController.java) 中各端点：

- `GET /api/outbound`、`GET /api/outbound/{id}`：列表/详情
- `POST /api/outbound`、`PUT /api/outbound/{id}`：创建/修改
- `POST /api/outbound/{id}/submit | /audit | /confirm | /cancel`：状态流转

> ⚠️ **当前出库 Controller 未使用 `@PreAuthorize("hasAuthority('stock:outbound:xxx')")` 进行细粒度方法级鉴权**——只要 JWT 通过、用户已登录，理论上就能调用所有出库接口。**真正的"按钮级权限"目前仅由前端控制**，存在被绕过的风险（直接调 API 即可越权）。

#### 业务校验（不属于权限，但属于安全网）

各 Service 方法对状态做严格校验，例如：

- `updateOrder` 只允许 status=0
- `submitOrder` 只允许 status=0
- `auditOrder` 只允许 status=1
- `confirmOutbound` 只允许 status=2 或 3
- `cancelOrder` 不允许 status=4

不满足时抛 `BusinessException`，由 `GlobalExceptionHandler` 统一处理。

### 4.3 前端：路由权限 & 按钮权限

#### 路由级（页面进入控制）

[router/index.js](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0608/label-01257-代码理解-1/Summer/frontend-admin/src/router/index.js#L60-L65) 定义出库页：

```js
{ path: 'stock/outbound', meta: { permission: 'stock:outbound' } }
```

[路由守卫](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0608/label-01257-代码理解-1/Summer/frontend-admin/src/router/index.js#L162-L210)：

1. 公开页（`meta.public`）放行
2. 无 token → `/login`
3. 首页/dashboard 直接放行
4. 权限为空时，调用 `userStore.fetchUserInfo()` 拉取
5. 路由 `meta.permission` 不在 `permissions` 中 → 重定向到 dashboard

#### 用户信息 & 权限存储

[stores/user.js](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0608/label-01257-代码理解-1/Summer/frontend-admin/src/stores/user.js#L6-L73)：

- `permissions`：扁平字符串数组，登录或调用 `/auth/userInfo` 时写入
- `hasPermission(code)` 工具方法

#### 按钮级（操作可见性）

[v-permission 指令](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0608/label-01257-代码理解-1/Summer/frontend-admin/src/directives/permission.js)：

- `mounted` 时检查权限码是否在 `userStore.permissions` 中
- 不满足则 `el.parentNode.removeChild(el)`，从 DOM 移除

> ⚠️ 在出库页面 [outbound/index.vue](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0608/label-01257-代码理解-1/Summer/frontend-admin/src/views/stock/outbound/index.vue#L52-L61) 中，操作列按钮**仅按 `row.status` 控制显示**（`v-if="row.status === 0"` 等），并**未直接使用 `v-permission`**进一步细分操作权限。也就是说"提交/审核/确认出库/取消"对所有有 `stock:outbound` 权限的人都可见可点。

### 4.4 权限分工小结

| 维度       | 前端职责                                                                   | 后端职责                                                                                   |
| ---------- | -------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------ |
| 认证       | 登录、保存 JWT、请求拦截器附带 token                                       | 校验 JWT、写入 SecurityContext、未登录返回 401                                             |
| 页面进入   | 路由守卫匹配 `meta.permission`                                             | （无）                                                                                     |
| 按钮可见   | `v-permission` + `row.status` 条件渲染                                     | （无）                                                                                     |
| 接口调用   | UI 限制操作入口                                                            | 仅校验"已登录"，**未对出库接口做细粒度方法级权限**                                          |
| 业务一致性 | 弹窗 `ElMessageBox` 二次确认                                               | Service 层做状态机校验、库存校验、`@Transactional` 保证扣减原子性                          |
| 风险       | 前端权限可被绕过（直接调 API）                                             | 缺少 `@PreAuthorize` 细粒度授权；缺少行锁导致并发超卖风险                                  |

---

## 5. 时序图（确认出库阶段）

```mermaid
sequenceDiagram
    autonumber
    participant U as 操作员
    participant V as outbound/index.vue
    participant API as OutboundController
    participant S as OutboundServiceImpl
    participant IM as InventoryMapper
    participant DB as MySQL

    U->>V: 点击「确认出库」
    V->>V: ElMessageBox 二次确认
    V->>API: POST /api/outbound/{id}/confirm (JWT)
    API->>S: confirmOutbound(id)
    S->>DB: select OutboundOrder by id
    DB-->>S: order (status=2)
    S->>S: 校验 status ∈ {2,3}
    S->>DB: select OutboundOrderItem list
    loop 每条明细
        S->>S: 回填 actualQuantity
        S->>IM: select Inventory where product/warehouse/batch & avail>0 LIMIT 1
        IM-->>S: inventory
        alt 库存不足
            S-->>API: throw BusinessException → 事务回滚
        else 充足
            S->>IM: update inventory (quantity-=, availableQty-=)
        end
    end
    S->>DB: update OutboundOrder (status=4, outboundTime=now)
    S-->>API: void
    API-->>V: Result.success
    V->>V: 刷新列表
```

---

## 6. 改进建议（仅供参考，不属于现状）

1. **后端方法级鉴权**：为出库各操作加上 `@PreAuthorize("hasAuthority('stock:outbound:submit')")` 等，防止前端被绕过。
2. **库存预占机制**：审核通过时即占用 `lockedQty`，确认出库时再 `quantity-`、`lockedQty-`，取消时释放。
3. **库存行锁**：扣减前 `SELECT ... FOR UPDATE` 或使用乐观锁版本号，避免并发超卖。
4. **跨批次拼库存**：当单条库存不足时，按 FIFO 多条拼凑而非直接报错。
5. **拣货状态完整化**：补充"开始拣货"接口，让 status=3 真正可达。
6. **取消时的库存回滚**：若未来引入预占，需在 `cancelOrder` 中释放锁定库存。

---

*文档生成时间：2026-06-09，基于当前代码静态分析。*
