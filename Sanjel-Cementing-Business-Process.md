# Sanjel 固井业务流程与系统边界

## 一、总体业务协作图（跨组织/角色层）

**粒度：公司/角色级，回答“谁和谁发生什么业务关系”。**

```mermaid
flowchart LR
    subgraph 客户侧["石油公司 / 钻井公司"]
        OIL["石油公司<br/>发出钻井/固井邀约"]
        DRILL["钻井公司<br/>钻井、提供井设计"]
        WITS_R["WITS 接收端<br/>钻井记录仪/操作台"]
    end

    subgraph SANJEL["Sanjel（固井服务公司）"]
        SALES["服务销售<br/>接触客户、定价"]
        ENG["固井工程师<br/>Job Design / 施工设计"]
        DISP["调度<br/>接电话、建 Call Sheet"]
        SUP["现场作业班长<br/>Supervisor"]
        CREW["泵车操作员/车队"]
        EXPRESS["E-Service Express<br/>本地作业系统"]
        DC["Data Collector<br/>数据采集"]
        PLC["PLC / 泵车传感器"]
        HMI["HMI<br/>人机交互操作屏"]
        WITS["WITS-Box<br/>按 WITS 协议向外发送数据"]
    end

    OIL -->|"邀约：钻井、固井"| SALES
    DRILL -->|"Stick Diagram / 井参数"| ENG
    ENG -->|"Job Design + 估价"| SALES
    SALES -->|"报价竞标"| OIL
    OIL -->|"中标后 Program 导入"| EXPRESS
    DRILL -->|"电话：预计固井时间"| DISP
    DISP -->|"创建 Call Sheet"| EXPRESS
    EXPRESS -->|"Job 信息/Unit/人员"| SUP
    SUP -->|"作业前确认、锁定数据包"| EXPRESS
    EXPRESS -->|"操作流程+参数"| DC
    DC -->|"推送"| HMI
    PLC -->|"传感器数据"| DC
    DC -->|"实时数据"| EXPRESS
    DC -->|"按 WITS 通道配置发送"| WITS
    WITS -->|"WITS 协议数据"| WITS_R
    HMI -->|"控制泵机/阀门"| PLC
    CREW -->|"现场操作"| HMI
```

**要点：**
- 客户侧是石油公司+钻井公司；Sanjel 是固井服务方。
- 销售定价、调度建 Call Sheet、工程师做 Job Design 是三条不同职责线。
- 数据流核心：PLC → Data Collector → E-Service Express（存档/监控）和 WITS-Box（给客户钻井记录仪）；反向是 E-Service Express → Data Collector → HMI（操作流程下发）。
- WITS-Box 是 Sanjel 侧设备，按 WITS 协议把数据发给钻井公司的接收端/操作台。

---

## 二、作业前准备流程图（Program → Call Sheet → Job Setup）

**粒度：作业前业务步骤级，回答“一个 Job 在开工前怎么被创建和确认”。**

```mermaid
flowchart TD
    A["石油公司/钻井公司<br/>发出固井邀约"] --> B["固井工程师拿到 Stick Diagram<br/>进行 Job Design"]
    B --> C["根据施工设计进行估价/报价"]
    C --> D["销售竞标"]
    D --> E{Sanjel 中标?}
    E -- 否 --> Z["结束"]
    E -- 是 --> F["Program 保存并导入<br/>E-Service Express"]
    F --> G["钻井公司电话通知<br/>预计固井时间"]
    G --> H["调度创建 Call Sheet"]
    H --> I["从 Program 拷贝：<br/>客户信息、井位、钻井公司、井参数、报价"]
    I --> J["调度与客户电话沟通<br/>可改量、不可改价"]
    J --> K{是否有风险/参数变化?}
    K -- 是 --> L["进入 Blank Approval 审批流<br/>Program 产生新 Revision 并重新导入"]
    L --> F
    K -- 否 --> M["Call Sheet 确定<br/>分配泵车/车队/人员"]
    M --> N["创建 Job<br/>Unit/Personnel 信息同步到 E-Service Express"]
    N --> O["Supervisor 选择 Current Job"]
    O --> P["Job Setup：<br/>指定作业班长、确认泵车参与作业"]
    P --> Q["复查 Procedure / Recipe<br/>与 Program 比较压力等参数"]
    Q --> R{参数可接受?}
    R -- 否 --> S["调整/审批"]
    S --> Q
    R -- 是 --> T["确认数据包并上锁<br/>状态变为 Confirmed"]
    T --> U["写入共享数据库<br/>Data Collector 可读"]
```

**要点：**
- 报价由销售锁定，调度只能改量不能改价。
- 有风险时走 Blank Approval，Program 出新 Revision。
- Job Setup 里 Supervisor 确认泵车是否参与作业、指定班长。
- 上锁/Confirmed 是数据下发的门槛；解锁会退回 In Progress。

---

## 三、作业执行与数据流流程图（PLC / Data Collector / HMI / WITS-Box）

**粒度：系统间数据流级，回答“实时数据怎么走、操作流程怎么下发”。**

```mermaid
flowchart LR
    subgraph 泵车侧["泵车 / 现场设备"]
        PLC1["PLC 1<br/>传感器采集"]
        PLC2["PLC 2<br/>传感器采集"]
        HMI["HMI 触摸屏<br/>操作员操作"]
    end

    subgraph 采集与本地["采集与本地系统"]
        DC["Data Collector"]
        DB[("本地 SQLite 数据库")]
        EXP["E-Service Express"]
        MQ["MQ 消息队列"]
    end

    subgraph 客户侧["客户侧"]
        WITS["WITS-Box<br/>按 WITS 协议发送"]
        RIG["钻井记录仪/操作台<br/>WITS 接收端"]
    end

    subgraph 云端["数据中心"]
        SERVER["服务器 / 数据中心"]
    end

    PLC1 -->|"实时传感器数据"| DC
    PLC2 -->|"实时传感器数据"| DC
    DC -->|"写入"| DB
    EXP -->|"读取/同步"| DB
    DC -->|"实时数据"| EXP
    EXP -->|"经 MQ 近半实时上传"| SERVER
    DC -->|"按 WITS 通道配置发送"| WITS
    WITS -->|"WITS 协议数据"| RIG
    EXP -->|"操作流程+参数<br/>经共享数据库"| DC
    DC -->|"下发"| HMI
    HMI -->|"控制阀门/泵机"| PLC1
    HMI -->|"控制阀门/泵机"| PLC2
    HMI -->|"执行结果回传"| DC
    DC -->|"写入结果表"| DB
    EXP -->|"读取执行状态"| DB
```

**要点：**
- PLC 数据一方面存档/监控（E-Service Express），一方面经 WITS-Box 实时发给客户钻井记录仪。
- 操作流程走反向：E-Service Express → 共享数据库 → Data Collector → HMI。
- 执行结果经 Data Collector 写另一张表，E-Service Express 读取后更新作业状态，避免 SQLite 互锁。
- 第一期只做正向推送，执行结果回传后续再做。
- WITS-Box 的通道配置决定“哪个通道发什么数据”，Data Collector 只需按配置发送。

---

## 四、系统边界协作图（E-Service Express 边界内 vs 边界外）

**粒度：系统边界级，回答“我们只做哪一块、外部谁负责”。**

```mermaid
flowchart TB
    subgraph 我们边界["E-Service Express 边界（我们负责）"]
        UI["UI：Job Setup / Recipe Package / 操作流程展示"]
        LOCK["确认与锁定机制<br/>In Progress → Confirmed"]
        WRITE["写入共享数据库<br/>操作流程+参数+标志"]
        READ["读取执行结果表<br/>更新作业状态"]
    end

    subgraph 外部["边界外（他方负责）"]
        DC["Data Collector<br/>读写共享库"]
        HMI["HMI / ICM 控制系统<br/>决定哪些步骤推到屏幕"]
        WITS["WITS-Box<br/>按 WITS 协议向客户发数据"]
        PLC["PLC / 传感器"]
        SRV["数据中心"]
    end

    UI --> LOCK --> WRITE
    WRITE -->|"共享数据库"| DC
    DC -->|"下发"| HMI
    PLC -->|"数据"| DC
    DC -->|"按 WITS 通道发送"| WITS
    DC -->|"结果表"| READ
    READ --> UI
    DC -->|"实时数据"| SRV
```

**要点：**
- 我们只做 E-Service Express 边界内的事：UI、确认锁定、写共享库、读结果更新状态。
- HMI 侧由控制系统开发员决定哪些步骤推到屏幕；我们只给“操作性/非操作性”标志。
- WITS-Box 属于边界外，由 Data Collector 按通道配置向它发送；它再按 WITS 协议发给钻井公司接收端。
- 组合关系才带子对象（is children），聚合关系只取自身、子对象靠键值事后组装；嵌套多层不做强行处理，与原元芳生成保持一致。

---

## 五、作业后简化流程

```mermaid
flowchart LR
    A["作业开始标志"] --> B["作业执行中<br/>实时监控曲线"]
    B --> C["End Job"]
    C --> D["填写账单信息<br/>只能改数量不能改价"]
    D --> E{是否有变更?}
    E -- 是 --> F["提交 Change Request<br/>变更申请"]
    E -- 否 --> G["Post Job 信息填写"]
    F --> G
    G --> H["作业归档<br/>按时间关联 PLC 数据"]
```

**要点：**
- 作业开始后修改会强制生成 Change Request。
- 账单只改实际用量，价格由销售锁定。
- PLC 历史数据不单独处理，按 Job 起止时间关联归档。

---

## 六、术语更正说明

| 原转写 | 更正 | 说明 |
|---|---|---|
| V-Box / with box / 位次 | **WITS-Box** | Sanjel 侧设备，按 WITS 协议把 PLC 采集数据发送给钻井公司钻井记录仪/操作台 |
| WITS | **WITS 协议/标准** | 钻井数据实时传输协议；WITS-Box 按通道配置决定哪个通道发什么数据 |
| HMI | 不变 | 人机交互界面，泵车上的触摸屏控制板，操作员在此执行操作流程 |

---

## 七、建议看图顺序

1. **总览协作图**：建立“客户—Sanjel—系统”的角色关系。
2. **作业前准备流程图**：理解 Program → Call Sheet → Job Setup → 锁定。
3. **执行与数据流图**：理解 PLC/Data Collector/HMI/WITS-Box 的双向数据流。
4. **边界协作图**：明确我们只做 E-Service Express 边界内的事。
