# Sanjel业务流模型

## High Level（高层次）

### Client vs Sanjel（客户与Sanjel）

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
