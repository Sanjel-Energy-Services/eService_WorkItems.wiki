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

