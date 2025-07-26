# Logistics-Process

```mermaid
sequenceDiagram
	actor OD as Operation Dispatch
box Logistics
	actor LD as Logistics Dispatch 
	participant  eSo as eSo
	participant  BPAVS as BPAVS
	actor BPO as Bulk Plant Operator
	actor BC as Bulker Crew
end

OD->>LD: Notify Material Demand
LD->>eSo: Create Product Haul
eSo->>eSo: Create Blend Request
eSo->>eSo: Create Shipping Load Sheet
eSo-->>BPAVS: Get Blend Request
BPO->>BPAVS: Mix Blend
BPAVS-->>eSo: Blend Completed
BPO->>BPAVS: Load Blend
BPAVS-->>eSo: Blend Loaded
LD->>BC: Call Bulker Crew
BC->>BC: Ship Blend
BC->>eSo: Blend On Location
```

> 中文翻译

# 物流流程

```mermaid
sequenceDiagram
	actor OD as 操作调度
box Logistics
	actor LD as 物流调度 
	participant  eSo as eSo
	participant  BPAVS as BPAVS
	actor BPO as 散装工厂操作员
	actor BC as 运输队
end

OD->>LD: 通知有物料需求
LD->>eSo: 创建产品运输
eSo->>eSo: 创建搅拌请求
eSo->>eSo: 创建运输装载单
eSo-->>BPAVS: 获取搅拌请求
BPO->>BPAVS: 开始搅拌
BPAVS-->>eSo: 搅拌完成
BPO->>BPAVS: 装货
BPAVS-->>eSo: 装货完成
LD->>BC: 呼叫运输队
BC->>BC: 运输
BC->>eSo: 在指定地点搅拌
```
