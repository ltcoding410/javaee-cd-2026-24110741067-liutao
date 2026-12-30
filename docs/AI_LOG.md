# AI 协作记录（AI_LOG）

- 更新日期：2026-12-30
- 记录对象：本仓库中 AI 参与的需求拆解、编码与文档产出
- 锚点：每条记录对应一次可验证的 git 提交，日期取提交日期
- 边界：只记已入库内容；未入库的临时脚本、页面截图（本地 `output/playwright/`，已被 `.gitignore` 忽略）不作为记录项，文档也不引用
- 与[需求文档](需求文档.md)配合阅读：那边写"要什么"，这里写"谁做的、做到哪一步、怎么验的"

## 1. 记录约定

| 项 | 约定 |
| --- | --- |
| 粒度 | 一次提交或一组同主题提交记为一个阶段 |
| AI 角色 | **生成**：起草代码/文档；**改写**：在既有结构上调整；**复核**：由 AI 自检一致性并提出修正 |
| 人工职责 | 环境准备（数据库密码、SSH 隧道、虚拟机）、真实 MySQL 上的部署验收、提交与验收决定 |
| 人工干预 | 只记可核实的人工复核项与决策；早期提交被压成 `first`–`five` 等单字信息，逐行改动已无法从提交中分离，不在此虚构具体修改点 |
| 不重复维护 | 端口、接口、迁移、部署命令分别在[配置说明](配置说明.md)、[接口与接入说明](接口与接入说明.md)、[数据库与迁移](数据库与迁移.md)、[部署指南](../DEPLOY.md)，此处只做链接 |

## 2. 阶段总览

| 阶段 | 提交 | 日期 | 主题 | 结果 |
| --- | --- | --- | --- | --- |
| 一 | `3442ecd` | 2026-11-03 | 工程骨架：Vue 3 + Vite 前端、Spring Boot 分层后端、首个 Flyway 迁移 | 可启动的前后端骨架 |
| 二 | `da4ac4b`、`96bf2dd` | 2026-11-08 | 目录、下单、积分、券、工作台雏形接入后端，新增 V4 | 业务闭环跑通 |
| 三 | `f739a90` | 2026-11-08 | 收敛为单一 `application.yml`，删除 demo/mysql 配置与内存演示目录 | 配置唯一来源 |
| 四 | `7ab9cf1`、`8d518ba` | 2026-11-19 | 门店选择页、`GET /api/stores`、V5 门店表与距离计算 | 选店 → 点单流程完整 |
| 五 | `d37e042`、`5e81e94` | 2026-12-01 | Dockerfile、Compose、systemd 模板、`verify.sh` 与根目录部署指南 | 两种部署形态落地 |
| 六 | `e1d4b53` | 2026-12-01 | 纠正 README 路由表（`/` 为选店、`/menu` 为点单） | 文档与实现一致 |
| 七 | `a4225e7`、`b9058a7` | 2026-12-02 | 外壳与样式细化；工作台补齐筛选搜索、汇总、商品上下架、券模板 | 工作台功能完整 |
| 八 | `20d4d8c` | 2026-12-02 | 工作台页面收尾与 `AdminManagementIntegrationTest` | 工作台有集成测试 |
| 九 | `02fe465` | 2026-12-02 | 课程实验报告归入 `docs/实验报告/` 并在文档中说明 | 归档不干扰文档体系 |
| 十 | `10d8609` | 2026-12-28 | 新增[需求文档](需求文档.md)与本文，更新文档索引与 README 说明 | 文档可追溯 |
| 十一 | 本次 | 2026-12-30 | 外部评审复核：逐条核实 7 条意见，修正验证依据与测试类口径 | 文档与代码对齐 |

## 3. 分阶段明细

### 阶段一：骨架（`3442ecd`）

- 目标：先把可运行的空壳立起来，避免一次性生成大量不可验证的代码。
- AI 产出：前端路由骨架与设计变量、后端 `admin / auth / catalog / ordering / payment / membership / coupon / common` 分包、`V1__initial_schema.sql` 建表。
- 人工复核：确认技术栈版本与课程要求一致；确认数据库连接方式。

### 阶段二：业务闭环（`da4ac4b`、`96bf2dd`）

- 目标：把"下单 → 支付 → 积分 → 兑换 → 用券 → 工作台推进"整条链路做成真实写库。
- AI 产出：`OrderService`（服务端计价、锁券、取餐码、状态推进、汇总）、`CouponService`（兑换与模板）、`MembershipService`、`AdminController`、`V4__product_display_and_demo_staff.sql`、`OrderFlowIntegrationTest` 与 H2 测试 schema。
- 人工复核：确认金额单位统一为分、券与积分的扣减顺序、演示账号是否保留。
- 关键决定：结算明确写成"模拟支付"，`payment_records.channel` 记 `MOCK`，不假装已接支付渠道。

### 阶段三：配置收敛（`f739a90`）

- 目标：消除三套配置与内存演示数据，避免"测试能跑、连库不能跑"。
- AI 产出：合并为单一 `application.yml`（`${DB_PASSWORD}` 无默认值）、删除 `application-demo.yml` / `application-mysql.yml` / `DemoCatalogService`，同步改写[配置说明](配置说明.md)与[快速开始](快速开始.md)。
- 人工复核：确认 `DB_PASSWORD` 缺失时启动即失败符合预期。

### 阶段四：门店选择（`7ab9cf1`、`8d518ba`）

- 目标：把"单门店"落成可感知的选择动作，而不是隐藏常量。
- AI 产出：`V5__store_locations.sql`（`stores` 表 + 5 家上海虚拟门店）、`JdbcStoreService` 的 Haversine 距离计算、`StoreController`、`StoreSelectPage.vue`、`StoreLocatorIntegrationTest`；`/menu` 增加"未选门店回选店页"的路由守卫。
- 人工复核：确认坐标越界与缺参校验、无定位时的展示顺序。

### 阶段五：部署产物（`d37e042`、`5e81e94`）

- 目标：让仓库本身能一键起服务，不依赖口头步骤。
- AI 产出：`backend/Dockerfile`（多阶段构建）、根目录 `docker-compose.yml`（MySQL 8.4 + 应用、健康检查、固定项目名）、`deploy/chaxu-api.service`、`deploy/verify.sh`（只读验证）、根目录 [DEPLOY.md](../DEPLOY.md)（Compose 与 Ubuntu 裸机两条从零路径）。
- 人工复核：在 Ubuntu 虚拟机上实跑 Nginx 8080 → 后端 8082 链路，确认 `verify.sh` 输出。
- 同时修正：原 `docs/部署指南.md` 内容并入根目录 `DEPLOY.md`，避免两处维护。

### 阶段六：文档纠偏（`e1d4b53`）

- 目标：路由表与实现不一致会让读者直接走错页面。
- AI 产出：README 路由表改为 `/` 选店、`/menu` 点单。
- 说明：这类小提交单独留痕，便于回溯"为什么文档里这么写"。

### 阶段七：工作台补齐（`a4225e7`、`b9058a7`）

- 目标：把工作台从"能看订单"补到"能处理一天的门店事务"。
- AI 产出：`AdminPage.vue` 的订单状态筛选与关键词搜索（取餐码/单号/顾客/商品）、汇总卡片、商品搜索与上下架、券模板新建/编辑/启停；后端补 `GET /api/admin/stats`、券模板增改与启停、`setAllAvailable`；同步更新[接口与接入说明](接口与接入说明.md)。
- 人工复核：用 STAFF 账号实操一遍接单到取餐，确认状态推进不跳级。

### 阶段八：收尾与测试（`20d4d8c`）

- AI 产出：工作台页面与样式收尾、`AdminManagementIntegrationTest`（识别与权限、商品上下架、券模板、汇总）。
- 人工复核：确认新增测试不影响既有 H2 测试 schema。

### 阶段九：实验报告归档（`02fe465`）

- 说明：`docs/实验报告/` 下 8 份 `.docx` 为课程实验材料，人工整理后归档，AI 未参与其内容生成，只在[README](../README.md)与[文档索引](README.md)中补充了"归档材料、不参与单一来源约定"的说明。

### 阶段十：文档补齐（`10d8609`）

- 产出：[需求文档](需求文档.md)（范围、角色、FR/BR/NFR 编号、验收标准、未实现清单）与本文；同步更新[docs/README.md](README.md)的阅读顺序、文档状态与单一来源表，以及根目录 [README.md](../README.md)的文档表格。
- 依据：逐条对照 `apps/web/src`、`backend/src/main/java`、`db/migration/V1–V5`、`docker-compose.yml`、`deploy/` 与现有 7 份文档，未写仓库中不存在的能力。

### 阶段十一：评审复核（本次）

- 触发：外部评审针对文档完整性、文档与代码一致性、提交规范提出 7 条意见，要求先核实再改。
- 核实结果：4 条不成立——`.trae/` 下只有编辑器与 MCP 缓存、无 SQL 脚本；门店种子在 `V5__store_locations.sql` 且为 5 条（V4 是商品展示字段与演示账号）；积分逻辑在 `membership/PointsPolicy.earned()`；`GET /api/admin/orders` 无分页参数，工作台为前端筛选。2 条成立或部分成立——需求文档缺验证依据、提交信息过简；1 条部分成立——本文对 `da4ac4b`、`20d4d8c` 只写了人工复核项。
- 修正：需求文档第 9 节新增「验证依据」；本文与[测试与验收](测试与验收.md)、[README](../README.md)的测试类口径统一为 6 个；补充人工干预的记录边界。
- 约束：评审引用的 `OrderServiceTest.java`、`V4stores.sql`、`PointsCalculator.java`、`AdminOrderController.java` 在仓库中不存在，未按原文引用；已推送提交不改写、不 force push，提交信息规范只对本次及后续提交生效。

## 4. AI 产出在代码中的分布

| 领域 | 主要文件 | AI 参与方式 |
| --- | --- | --- |
| 前端页面 | `apps/web/src/pages/*.vue`（9 个页面） | 生成后按设计约定改写，样式集中在 `styles.css` |
| 前端状态 | `stores/auth.ts`、`stores/shop.ts`、`data/catalog.ts` | 会话、购物袋、目录与类型定义 |
| 认证与安全 | `auth/SecurityConfiguration`、`AuthRateLimitFilter`、`AuthService` | 生成并复核规则顺序（公开接口 → 后台角色 → 其余需登录） |
| 下单与支付 | `ordering/OrderService`、`payment/PaymentGateway` | 计价、锁券、状态机、幂等；支付仅接口 |
| 会员与券 | `membership/*`、`coupon/*` | 积分策略、兑换事务、模板管理 |
| 门店 | `store/*` + V5 | 距离计算与排序 |
| 工作台 | `admin/AdminController`、`AdminPage.vue` | 订单、商品、券、汇总四块 |
| 数据库 | `db/migration/V1–V5`、`src/test/resources/*.sql` | 结构、种子数据与 H2 测试 schema |
| 部署 | `Dockerfile`、`docker-compose.yml`、`deploy/`、`DEPLOY.md` | 两条部署路径与验证脚本 |
| 文档 | `README.md`、`docs/`、`DEPLOY.md` | 全部文档由 AI 起草、人工核对后提交 |

## 5. 人工负责、AI 不替代的部分

| 事项 | 原因 |
| --- | --- |
| 数据库密码、SSH 隧道、虚拟机与端口转发 | 属于个人环境与凭据，不进仓库（见[注册登录与本地联调](注册登录与本地联调.md)） |
| 真实 MySQL 上的 V1–V5 实跑与部署验收 | AI 无目标环境，只能提供命令与清单 |
| 演示账号清理、HTTPS 与 `SESSION_COOKIE_SECURE=true` 的实跑确认 | 上线决策，不由 AI 代为执行 |
| 课程实验报告 `.docx` | 人工材料，仅归档 |
| 提交、分支与发布节奏 | 由人工决定 |

## 6. 验证方式与已知未验证项

写入仓库前实际做过的验证：

- `npm run build`（`vue-tsc -b` + `vite build`）通过，产物在根目录 `dist/`。
- `mvn test` 使用 H2 内存库（`MODE=MySQL`）运行后端集成测试，覆盖认证、限流、下单支付积分券、门店距离、工作台管理。
- `node --test apps/web/tests/auth-session.test.mjs` 运行 3 项前端会话测试（退出请求去重、失败可重试、过期刷新不能恢复账号），当前全部通过；该文件不在 `package.json` 脚本中，需手动执行。

仍未验证：

- 真实 MySQL 上的完整部署验收（Flyway V1–V5 实跑）。
- HTTPS 与 `SESSION_COOKIE_SECURE=true` 的实际效果。
- 真实支付、退款、定时关单、审计与独立报表（均未实现，见[需求文档](需求文档.md)第 10 节）。

与[测试与验收](测试与验收.md)的关系：测试命令与手工验收清单在那边维护，本文不重复；该文档的测试类口径已随阶段十一同步为 6 个测试类、16 个用例，与仓库现状一致。

## 7. 后续协作建议

1. 新需求先写进[需求文档](需求文档.md)的 FR / BR 编号，再改代码，避免文档与实现再次分叉。
2. 迁移只追加：结构变更写 `V6__xxx.sql`，不改已执行的 V1–V5；有迁移的发布先备份。
3. 金额永远是整数分；价格、积分、券状态只信服务端，前端不传可信价格。
4. 权限判断只在服务端生效，新增 `/api/admin/**` 接口默认视为 STAFF / ADMIN 范围。
5. 写请求保留 CSRF；新增写接口时同步在前端补 token 获取。
6. 文档遵守单一来源：同一主题只改一个文件，其余位置改为链接。
