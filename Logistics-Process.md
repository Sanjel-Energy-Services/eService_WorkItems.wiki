# Logistics-Process 物流流程

```mermaid
sequenceDiagram
	actor OD as Operation Dispatch<br>操作调度
box Logistics
	actor LD as Logistics Dispatch<br>物流调度 
	participant  eSo as eSo
	participant  BPAVS as BPAVS
	actor BPO as Bulk Plant Operator<br>散装工厂操作员
	actor BC as Bulker Crew<br>运输队
end

OD->>LD: Notify Material Demand<br>通知有物料需求
LD->>eSo: Create Product Haul<br>创建产品运输
eSo->>eSo: Create Blend Request<br>创建搅拌请求
eSo->>eSo: Create Shipping Load Sheet<br>创建运输装载单
eSo-->>BPAVS: Get Blend Request<br>获取搅拌请求
BPO->>BPAVS: Mix Blend<br>开始搅拌
BPAVS-->>eSo: Blend Completed<br>搅拌完成
BPO->>BPAVS: Load Blend<br>装货
BPAVS-->>eSo: Blend Loaded<br>装货完成
LD->>BC: Call Bulker Crew<br>呼叫运输队
BC->>BC: Ship Blend<br>运输
BC->>eSo: Blend On Location<br>在指定地点搅拌
```
