### Current Process (AS IS) Summary 


```mermaid  
flowchart TD
   
    A["Receive email from Sales\n收到销售邮件"] --> B["Acknowledge job request\n确认工单请求"]
    B --> C["Analyze Stick Diagram for required information
分析Stick Diagram获取所需信息"]
    C --> D["Open Job Design Template
打开工单模板"]
    D --> E["Enter Stick Diagram info into Template
输入Stick Diagram信息"]
    E --> F["Search Lab Database for Required Blends
在实验室数据库中查找搅拌请求"]
    F --> G{"Is updated pilot testing required?
是否需要更新测试？"}
    G -- Yes --> H["Create Test Request
创建测试请求"]
    G -- No --> J
    H --> J["Enter Blends and Performance Data into Template"]
    J --> K{"Are procedures updated?
是否需要更新手册？"}
    K -- Yes --> L["Update Procedures
更新手册"]
    K -- No --> N
    L --> N["Update Pricing as directed by Sales
按销售指导更新价格"]
    N --> O["Submit for Peer Review
提交给同事审核"]
    O --> P["Submit for Final Approval
提交给客户审核"]
    P --> Q["Approved
审核通过"]
    

```
### Current Process (AS IS) Expanded 

```mermaid 
flowchart TD

%% Intake 接单
A[Start] --> B[Receive Request - Via Email
收到搅拌请求邮件]
B --> C[Acknowledge Received
请求确认]
C --> D{Enough Info?
信息完整?}
D -- Yes --> F[Open Template
打开模板]
D -- No --> E[Request More Info
请求完整信息] --> C

%% Template Flow 模板流程
F --> G{Type of Template
模板类型判定}
G -- Similar<br>熟悉 --> H{Similar Enough?<br>足够熟悉}
H -- Yes --> I[Modify/Update Well Data<br>修改更新油井信息]
H -- No --> J[Input Client/Well/Contact Info<br>输入客户/油井/联系人信息]
I--> K
G -- New --> J

J --> K{Area History Available?<br>历史数据可用?}
K -- No --> L[Gather More Info via SMEs
获取更多信息]
L --> M[Review Blend Data Based on Well Parameters
根据油井参数审核搅拌数据]
K -- Yes --> M

M --> N{Blend Data Available?
搅拌数据可用?}
N -- No --> O[Create Test Request<br>创建测试请求]
O --> P{Does Blend Meet Specs<br>搅拌是否符合规格?}
P -- No --> O
P -- Yes --> Q[Update Results<br>更新测试结果]
N -- Yes --> R{Are Blend Properties Adequate<br>搅拌参数是否够用?}
R -- No --> O
R -- Yes --> Q

Q --> S[Input Blend Data<br>输入搅拌数据]
S --> T[Update Procedures<br>更新程序]

%% Complexity and Simulation 复杂度和模拟
T --> U[Update & Confirm Complexity Matrix Score<br>更新确认复杂度矩阵得分]
U --> V{Simulation Required<br>是否需要模拟?}
V -- Yes --> W[Create Simulation<br>创建模拟]
W --> X[Update Procedures<br>更新程序]
V -- No --> X

%% Costing 定价
X --> Y{CS Approves Pricing<br>CS是否批准定价?}
Y -- No --> Z[Perform Cost Analysis<br>执行成本分析]
Z --> AA[Set Pricing - PC/PR/Discount<br>设置定价 - PC/PR/折扣]
AA --> AB[Update Complexity Matrix Score<br>更新复杂度矩阵得分]
Y -- Yes --> AC[Create PDF<br>创建PDF]
AB --> AC

%% Review 审核
AC --> AD[Review Job Design and Complexity Matrix<br>审核作业设计和复杂度矩阵]
AD --> AE{Job Design Correct<br>作业设计是否正确?}
AE -- No --> AF[Modify/Revise Program<br>修改/修订程序] --> AC
AE -- Yes --> AG[Create Import File<br>创建导入文件]

%% Submission 提交
AG --> AH[Open eProgram<br>打开eProgram]
AH --> AI[Import Program<br>导入设计]
AI --> AJ{Import Ready<br>准备完成?}
AJ -- No --> AK[Modify Program<br>修改设计] --> AI
AJ -- Yes --> AL[Save PDF in Ops Folder<br>保存PDF到Ops文件夹]
AL --> AM[Email Client/CS<br>发送邮件给客户/CS]

%% CWOP / Updates CWOP/更新
AM --> AN[Create CWOP Document<br>创建CWOP文档]
AN --> AO{Job Design Update Required<br>需要更新作业设计?}
AO -- Yes --> AF
AO -- No --> AP[End]

```


### Future Process (TO BE) 未来流程（待定）

```mermaid 
flowchart TD
subgraph "Intake & Prioritization 接单&优先级"
	A[Receive Program Request FreshService or a different App<br>通过FreshService或其他APP接收作业请求]
	B[Log Request in FreshService/New App<br>在FreshService/新APP中记录请求]
	C[Prioritize and Assign Program Request<br>按优先级分配作业请求]
	D[Send Acknowledgement Notification to Sales<br>发送确认通知给销售]
	A --> B
	B --> C
	C --> D
end

subgraph "Job Design Initialization 作业设计初始化"
	E[Import Stick Diagram using Integration Tool - e.g. Relay,Airtable e.t.c<br>使用集成工具导入Stick Diagram - 例如Relay,Airtable等]
	F[Extract & Populate Well Info - OH, Casing, Formation, etc.<br>提取并填充井信息 - OH, Casing, Formation等]
	G[Auto-generate Well Diagram & Populate Template<br>自动生成井图并填充模板]
	D --> E
	E --> F
	F --> G
end

subgraph "Simulation Integration"
	G --> H{Simulation or Job Design First<br>先进行模拟还是作业设计?}
	H -- "Start with Cementics Simulation<br>先模拟" --> I[Run Simulation in Cementics<br>在Cementics中运行模拟]
	I --> J[Export Simulation Output for Job Design Tool<br>将模拟输出导出到作业设计工具]
	H -- "Start with Job Design<br>先设计" --> K[Build Initial Job Design<br>构建初始作业设计]
	K --> L[Export Data to Cementics for Simulation<br>将数据导出到Cementics进行模拟]
	J --> M[Merge Data into Final Job Design Template<br>将数据合并到最终作业设计模板中]
	L --> M
	M --> N[Confirm Data Roundtrip Completeness<br>确认数据完整性]
end

subgraph "Design Development"
	N --> O[Pull Blends from Lab DB via Blend Selection Interface<br>在Lab DB中拉取搅拌数据]
	O --> P{Is Blend Too Old<br>搅拌数据过于陈旧?}
	P -- Yes --> Q[Auto-trigger Pilot Test Request<br>自动触发请求]
	P -- No --> R[Use Existing Blend<br>使用已有搅拌数据]
	Q --> S[Notify Lab of Upcoming Work<br>通知实验室即将进行的工作]
	R --> S
	S --> T[Auto-fill Performance & Lab Blend ID in Template<br>自动填充模板中的性能和实验室搅拌ID]
	T --> U[Run Volume & XS Calculations Automatically<br>自动运行体积和XS计算]
	U --> V[Add Well-specific Procedures, Key Instructions<br>添加井特定程序和关键指令]
	V --> W[Apply Area-Specific or Client-Specific Procedures<br>应用区域特定或客户特定程序]
end

subgraph "Review & Approval"
	W --> X[Determine Review Level Based on CM Score<br>根据CM评分确定评审级别]
	X --> Y{CM Score Color<br>判定CM评分颜色?}
	Y -- Green --> Z[Peer Review<br>同事审核]
	Y -- Yellow --> AA[Manager Review<br>经理审核]
	Y -- Red/Black --> AB[Manager & SLT Approval<br>经理和SLT共同审批]
	Z --> AC[Approve Program in FreshService or Teams or the New app<br>在FreshService或Teams或新应用中审批程序]
	AA --> AC
	AB --> AC
end

subgraph "Costing & Client Output定价和客户输出"
	AC --> AD[Push Program to Costing Tool - Optional Integration<br>将程序推送到定价工具 - 可选集成]
	AD --> AE[Sales Team Updates Pricing<br>销售团队更新定价]
	AE --> AF[Auto-generate Client Facing Document<br>自动生成面向客户的文档]
	AF --> AG[Select Document Type: Product Summary, Procedure, etc.<br>选择文档类型：产品摘要、程序等]
	AG --> AH[Send Document to Client<br>发送文档给客户]
end

subgraph "Forecast & Reporting"
	AC --> AI[Link Program to Sales & Ops Forecast<br>将程序链接到销售和运营预测]
	AI --> AJ[Enable Program Per Well, Multiwell, or Pad<br>启用每个井、多井或平台程序]
	AJ --> AK[Update DRB Page & Ops Forecast Dashboard<br>更新DRB页面和运营预测仪表板]
end
```
