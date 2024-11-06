# High Level

## Client vs Sanjel

```mermaid
sequenceDiagram
box Oil & Gas Industry
    actor Client 
    actor Sanjel
end
    Client->>Sanjel: Cementing Service Invitation
    Sanjel->>Client: Service Proposal & Bidding
    Client->>Sanjel: Bidding Result
    Client->>Sanjel: Cementing Service Request
    Sanjel->>Sanjel: Perform Cementing Service
    Sanjel->>Client: Service Report & Invoice
    Client->>Sanjel: Make Payment
    Sanjel->>Sanjel: Post Job Analisys
    

```

# Sanjel Internal Flow

## Service Proposal & Bidding

```mermaid
sequenceDiagram
    actor Client 

box Sanjel
    actor Sales
    actor Engineering
    actor Operation
    actor Logistics
    actor accounting
end
    Client->>+Sales: Cementing Service Invitation
    Sales->>+accounting: Credit Checking
    accounting-->>-Sales: Credit Result
    Sales->>+Engineering: Request Job Design
    Engineering -->>-Sales: Job Design
    Sales->>Sales: Prepare Job Proposal & Bid
    Sales->>Sales: Sales Forecast
    Sales-->>-Client: Service Proposal & Bid
```

## Bidding Result

```mermaid
sequenceDiagram
    actor Client 

box Sanjel
    actor Sales
    actor Engineering
    actor Operation
    actor Logistics
    actor accounting
end
    Client->>+Sales: Bidding Result
    alt Won
      Sales->>Operation: Notify
      Operation->>Operation: Operation Forecast
      Operation->>Operation: Resource Planning
      Operation->>Logistics: Notify
      Logistics->>Logistics: Material Forecast
    end
    opt Lost
      Sales->>Sales: Archive Proposal
    end

```

## Cementing Service Request

```mermaid
sequenceDiagram
    actor Client 

box Sanjel
    actor Operation
    actor Logistics
    actor accounting
end
    Client->>Operation: Cementing Service Request
    Operation->>Operation: Find Program
    Operation->>Client: Request Job Info Confirmation
    Client-->>Operation: Confirm Job Infomation
    Operation->>Operation: Create Call Sheet
    Operation->>Operation: Plan Crew
    Operation->>Operation: Plan Equipment
    Operation->>Operation: Plan Material
    Operation-->>Logistics: Notify
    Logistics->>Logistics: Prepare Material
    Logistics->>Logistics: Deliver Material

```
## Deliver Material

```mermaid
sequenceDiagram
    actor Logistics

box Product Haul System
    participant ProductHaulBoard
end
    Logistics->>ProductHaulBoard: Schedule Product Haul
    Logistics->>ProductHaulBoard: View Product Haul
    Logistics->>ProductHaulBoard: Re-Schedule Product Haul
    Logistics->>ProductHaulBoard: Cancel Product Haul

```