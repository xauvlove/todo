# todo — 零售 & 导购业务架构图集

> 一个用 PlantUML 沉淀**零售中台**与**导购(分销员)业务**系统设计的文档仓库。

[![diagrams](https://img.shields.io/badge/diagrams-76-blue)](src/main/resources/plants)
[![format](https://img.shields.io/badge/format-PlantUML-orange)](https://plantuml.com)

---

## 这是什么

本仓库**不是一个可运行的应用**,而是一份技术设计文档集。

它借用 Maven / IDEA 的工程骨架(`pom.xml` + `todo.iml`)来组织和预览图表文件 —— 整个 `src` 目录下**没有任何 Java 代码**,只有 **76 个 `.puml` 文件**。之所以套一层 Maven 工程,是为了在 IntelliJ IDEA 里直接用 PlantUML 插件打开、实时渲染和跳转。

这些图记录了两条业务线在需求设计、系统重构、问题排查过程中的链路梳理:

- **链路还原** —— 把跨多个微服务的调用过程画成时序图,便于交接与评审
- **影响面评估** —— 改造前用脑图/用例图盘点受影响的模块与数据表
- **问题复盘** —— 把线上遇到的消息乱序、延迟、幂等等问题用时序图固化下来
- **新旧方案对比** —— 同一流程保留 `现状` / `new` 两个版本,直观呈现重构前后差异

---

## 仓库结构

```
todo/
├── pom.xml                     # 空壳 Maven 工程(com.xauv:todo:1.0-SNAPSHOT,无依赖)
├── todo.iml                    # IDEA 模块描述
└── src/main/resources/plants/  # 全部图表
    ├── 导购/                   # 51 张 —— 导购(分销员)业务
    │   ├── 金牌导购/                   14
    │   ├── 导购任务重构/               12
    │   ├── 帐号合并/                    9  (含 new/ 子目录 4 张)
    │   ├── 业绩明细/业绩明细接入ES/      5
    │   ├── 交易消息易出的问题/           4
    │   ├── 导购大赛-商家内部赛/          3
    │   ├── 导购商业化业绩模块/           2
    │   ├── 导购业绩拆分新系统/           1
    │   └── 导购一期部门业绩/             1
    └── 零售/                   # 25 张 —— 零售交易 / 营销中台
        ├── 总结/                       17
        │   ├── PC收银扫码点单购物车流程/   8
        │   ├── 增量逻辑/                 6
        │   └── 营销计算/                 3
        ├── 组合套餐/                    3
        ├── 移动端分页拉商品/             3
        └── PAD收银布局灰度/              2
```

---

## 内容导览

### 导购 (`plants/导购/`)

围绕导购员的**报名 → 接单 → 业绩归属 → 提成结算 → 奖励发放**全链路。

| 目录 | 主要内容 |
|---|---|
| **金牌导购** | 导购员业绩 PK 活动。报名校验(店铺白名单 → 分销员身份 → 重复报名)、支付/完成/退款消息对业绩的增减、**等位排名**算法、**前 100 名锁榜**与奖励发放的 TSP 流程 |
| **导购任务重构** | 以 DDD 风格重做的任务体系。覆盖任务的**创建 / 下发 / 启动 / 执行 / 审核 / 结束**六个阶段,并细分「加好友」「回访」「商城新客加好友」三类任务。图中可见 `GuideTaskWriteService`、`GuideTaskValidator`、`GuideTaskFactory`、`GuideTaskDomainService`、`GuideTaskRepository` 等分层对象 |
| **帐号合并** | 导购换绑/合并账号时的数据迁移。含旧流程、`new/` 新流程(任务创建入口、任务执行、**机器人健康检查与重试**、组件分层)、以及跨 `retail-sales` / 财务中台的数据依赖与影响面 |
| **业绩明细接入 ES** | 导购订单从 DB 查询切换到 Elasticsearch 的改造:新增/退款的同步逻辑、全量+增量两阶段刷数据、以及触发 `base_order` 更新的全部时机盘点 |
| **交易消息易出的问题** | 四个典型线上问题的复盘 —— 导购一期**消息乱序**、金牌导购**消息延迟**(跨 0:00 锁榜)、导购大赛**有退款消息无支付消息**、**订单支付时间为空** |
| **导购大赛 / 商业化业绩 / 业绩拆分** | 商家内部赛的奖励发放与资金转账回调;业绩模块从免费版拆分为商业化版本的影响面脑图 |

**核心数据表**:`shopping_guide_base_order`(导购订单,业绩/提成/邀请奖励三张表均依赖它)、`shopping_guide_achievement_order`、`shopping_guide_commission_order`、`shopping_guide_invitation_order`、`shopping_guide_sales_performance`、`salesman_rank_log`、`salesman_achievement_details_log`、`salesman_reward`。

### 零售 (`plants/零售/`)

围绕**收银端购物车**与**营销活动计算/同步**。

| 目录 | 主要内容 |
|---|---|
| **PC收银扫码点单购物车流程** | 按 `prepared → execute → post` 三段式拆解购物车查询:初始化参数、查询购物车(Redis)、库存及商品信息填充、价格计算(JS 计价)、优惠合并、保存购物车(C 端不过期 / 其它 1 天过期) |
| **增量逻辑** | 营销活动**增加 / 更新 / 失效 / 删除**四种变更对 `ru_activity`、`ru_activity_shop_join`、`ru_activity_item_join` 的写入规则,以及移动端拉取 8 种活动增量状态的逻辑 |
| **营销计算** | `retail-ump-calculation` 的计算链路:校验 → 两阶段 `prepareData`(限时折扣、会员权益、积分抵现、优惠券)→ JS 计价。含 `InputOrderBuilder` / `PromotionDetail` 输入模型类图 |
| **组合套餐** | 套餐活动从 `ump` 同步到 `retail-ump` 的消息流程,及 PC 收银下单全链路 |
| **移动端分页拉商品** | 活动商品数过多导致移动端超时的问题。现状图 + 改造方案:超过 500 条时按 `deviceId + lastPullTime + activityId + pageNo` 分批写入 KV,首批 500、后续每批 1000,拉到末页清理 |
| **PAD收银布局灰度** | 按 `kdtId % 100 <= passThreshold`(Apollo 配置)做灰度放量的规则与会员详情页链路 |

---

## 涉及的服务与中间件

图中反复出现的参与方,可据此快速建立系统拓扑认知:

**零售域** `retail-sales`(出现最频繁,导购业务核心) · `retail-trade-cart` · `retail-trade-cal` · `retail-trade-core` · `retail-ump` / `retail-ump-calculation` · `retail-product-ic` · `retail-finance-performance`

**导购域** `ebiz-salesman` / `salesman-api` · `salesman-center` · `guide-event` · `guide-performance`

**上游 & 平台** `trade-core`(交易) · `ump`(营销平台) · `scrm` · `tsp`(任务调度/延时回调) · `apollo`(配置中心) · `nsq`(消息队列) · `redis` / `KV` · `ES` · `DB` / `DB-mi` / `DP`

> 命名约定中的 `kdtId`(店铺 ID)、`shopDisplayNo`、`salesmanId` 等字段贯穿各图。

---

## 如何查看

### 方式一:IntelliJ IDEA(推荐)

1. 用 IDEA 直接打开本仓库(已带 `.iml`,会识别为 Maven 工程)
2. 安装插件 **PlantUML Integration**
3. 本机需要 [Graphviz](https://graphviz.org/download/)(渲染非时序图所必需)
   ```bash
   brew install graphviz        # macOS
   sudo apt install graphviz    # Debian/Ubuntu
   ```
4. 点开任意 `.puml`,右侧即为实时预览

### 方式二:VS Code

安装 **PlantUML** 扩展,打开 `.puml` 后按 `Alt+D` 预览。

### 方式三:命令行批量导出

```bash
# 需要 java + graphviz,并下载 plantuml.jar
java -jar plantuml.jar -tsvg -r "src/main/resources/plants/**/*.puml"
# -tsvg 可换成 -tpng;-r 递归处理子目录
```

### 方式四:在线

把文件内容粘贴到 [PlantUML Web Server](https://www.plantuml.com/plantuml/uml/)。

---

## 约定

- **图表类型**:74 个文件为 `@startuml`(时序图 / 活动图 / 用例图 / 状态图 / 类图 / 组件图)+ 2 个为 `@startmindmap`(影响面脑图);其中 `零售/总结/PC收银扫码点单购物车流程/初始化参数.puml` 单文件内含两段图,合计 77 段
- **命名**:文件名即业务语义,直接用中文;`xxx.现状.puml` 表示改造前,`new/` 目录或 `xxxnew.puml` 表示改造后方案
- **注释**:大量关键约束写在 `note` 块里(如过期策略、白名单校验顺序、幂等判断依据),**读图时务必展开 note**,主干箭头只是骨架
- **样式**:常见统一皮肤为 `skinparam backgroundColor #EEEBDC` + `LifeLineBackgroundColor #8CCEF1`,新增图表建议沿用以保持视觉一致

---

## 提醒

本仓库内容来源于真实业务系统的内部设计梳理,包含服务名、数据表名等实现细节。**请勿公开传播或用于商业用途**,仅作个人技术归档与学习参考。
