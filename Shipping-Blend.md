# Shipping-Blend

```mermaid
sequenceDiagram
actor A as Bulker Crew

box Shipping Load Sheet
	participant B as Crew Status
	participant  C as Departure
	participant  D as From Bin
	participant E as Destination
	participant F as To Bin
end

A->>B: Shipping Blend
B-->>B: Load Requested
B->>C: Drive to Depature location
C->>D: Load Blend from Bin
D-->>B: Set as Loaded
C->>C: Set Out
C-->>B: Set as En Route
C->>E: Drive to Destination
E->>F: Offload Blend
F-->>B: Set as On Location
E->>E: Leave and Return
E-->>B: Set as On Way In
E->>C: Drive back
C-->>B: Set as Returned
```

> 中文翻译

# 水泥运输

```mermaid
sequenceDiagram
actor A as 散装运输团队

box 运输单
	participant B as 团队状态
	participant  C as 起程
	participant  D as 起始罐
	participant E as 目的地
	participant F as 目的罐
end

A->>B: 运输搅拌水泥
B-->>B: 装载请求
B->>C: 前往起始地
C->>D: 装载搅拌水泥
D-->>B: 设置已装载状态
C->>C: 设置出发状态
C-->>B: 设置在途状态
C->>E: 前往目的地
E->>F: 卸载搅拌水泥
F-->>B: 设置到达状态
E->>E: 离开并返回
E-->>B: 设置在途状态
E->>C: 返回
C-->>B: 设置返回状态
```
