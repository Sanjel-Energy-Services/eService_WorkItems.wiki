# Shipping-Blend 水泥运输

```mermaid
sequenceDiagram
actor A as Bulker Crew<br>散装运输团队

box Shipping Load Sheet<br>运输单
	participant B as Crew Status<br>团队状态
	participant  C as Departure<br>起程
	participant  D as From Bin<br>起始罐
	participant E as Destination<br>目的地
	participant F as To Bin<br>目的罐
end

A->>B: Shipping Blend<br>运输搅拌水泥
B-->>B:Load Requested<br>装载请求
B->>C: Drive to Depature location<br>前往起始地
C->>D: Load Blend from Bin<br>装载搅拌水泥
D-->>B: Set as Loaded<br>设置已装载状态
C->>C: Set Out<br>设置出发状态
C-->>B: Set as En Route<br>设置在途状态
C->>E: Drive to Destination<br>前往目的地
E->>F: Offload Blend<br>卸载搅拌水泥
F-->>B: Set as On Location<br>设置到达状态
E->>E: Leave and Return<br>离开并返回
E-->>B: Set as On Way In<br>设置在途状态
E->>C: Drive back<br>返回
C-->>B: Set as Returned<br>设置返回状态
```