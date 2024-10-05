# High Level（高层次）

## Client vs Sanjel（客户与Sanjel）

```mermaid

sequenceDiagram
box 油气行业
    actor 客户 
    actor Sanjel
end
    客户->>Sanjel: 固井服务邀请
    Sanjel->>客户: 服务提案与投标
    客户->>Sanjel: 投标结果
    客户->>Sanjel: 固井服务请求
    Sanjel->>Sanjel: 执行固井服务
    Sanjel->>客户: 服务报告与发票
    客户->>Sanjel: 付款
    Sanjel->>Sanjel: 工作后分析

```
# Sanjel Internal Flow（Sanjel 内部流程）
## Service Proposal & Bidding（服务提案与投标）

```mermaid
sequenceDiagram
    actor 客户 

box Sanjel
    actor 销售
    actor 工程
    actor 运营
    actor 物流
    actor 会计
end
    客户->>+销售: 固井服务邀请
    销售->>+会计: 信用检查
    会计-->>-销售: 信用结果
    销售->>+工程: 请求工作设计
    工程-->>-销售: 工作设计
    销售->>销售: 准备工作提案与投标
    销售->>销售: 销售预测
    销售-->>-客户: 服务提案与投标 


```