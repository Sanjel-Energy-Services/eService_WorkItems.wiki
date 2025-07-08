# 高层次

## 客户与Sanjel

```mermaid
sequenceDiagram
box Oil & Gas Industry
	actor Client as 客户
	actor Sanjel
end
	Client->>Sanjel: 固井服务邀请
	Sanjel->>Client: 服务提案与投标
	Client->>Sanjel: 投标结果
	Client->>Sanjel: 固井服务请求
	Sanjel->>Sanjel: 执行固井服务
	Sanjel->>Client: 服务报告与发票
	Client->>Sanjel: 付款
	Sanjel->>Sanjel: 工作后分析
```

# Sanjel 内部流程

## 服务提案与投标

```mermaid
sequenceDiagram

actor Client as 客户

box Sanjel
	actor Sales as 销售
	actor Engineering as 工程
	actor Operation as 运营
	actor Logistics as 后勤
	actor accounting as 会计
end

Client->>+Sales: 固井服务邀请
Sales->>+accounting: 信用检查
accounting-->>-Sales: 信用结果
Sales->>+Engineering: 请求工作设计
Engineering -->>-Sales: 工作设计
Sales->>Sales: 准备工作提案与投标
Sales->>Sales: 销售预测
Sales-->>-Client: 服务提案与投标
```

## 投标结果

```mermaid
sequenceDiagram

actor Client as 客户

box Sanjel
	actor Sales as 销售
	actor Engineering as 工程师
	actor Operation as 运营
	actor Logistics as 后勤
	actor accounting as 财务
end

Client->>+Sales: 投标结果
alt 中标
	Sales->>Operation: 通知
	Operation->>Operation: 运营预估
	Operation->>Operation: 资源规划
	Operation->>Logistics: 通知
	Logistics->>Logistics: 物料预估
else 失标
	Sales->>Sales: 归档提案
end
```

## 固井服务请求

```mermaid
sequenceDiagram
	actor Client as 客户

box Sanjel
	actor Operation as 运营
	actor Logistics as 后勤
	actor accounting as 会计
end
Client->>Operation: 固井服务请求
Operation->>Operation: Find Program
Operation->>Client: 请求作业信息确认
Client-->>Operation: 确认
Operation->>Operation: 创建调度单
Operation->>Operation: 人员规划
Operation->>Operation: 设备规划
Operation->>Operation: 物料规划
Operation-->>Logistics: 通知
Logistics->>Logistics: 物料准备
Logistics->>Logistics: 物料运输
```

## 物料运输

```mermaid
sequenceDiagram
	actor Logistics as 后勤

box Product Haul System
	participant ProductHaulBoard as 产品运输看板
end
	Logistics->>ProductHaulBoard: 计划产品运输
	Logistics->>ProductHaulBoard: 查看产品运输
	Logistics->>ProductHaulBoard: 重新计划产品运输
	Logistics->>ProductHaulBoard: 取消产品运输
```

## 搅拌测试前置流程分解

### 搅拌请求流程

```mermaid
sequenceDiagram

actor Client as 客户
participant RigJob as 钻井作业

box Sanjel
	actor Dispatch as 调度
	actor Logistics as 后勤
	actor Engineer as 工程师
	participant ProductHaul as 产品运输
	participant BlendRequest as 搅拌请求
	participant TestRequest as 测试请求
	actor Lab as 实验室
end
Client->>Dispatch: 发送作业请求
Dispatch->>RigJob: 确认请求
RigJob-->>Logistics: 需要搅拌
alt 在租用场地存储搅拌物
	Logistics->>ProductHaul:计划运输
	ProductHaul->>BlendRequest:创建搅拌请求
else 在本地存储搅拌
	Logistics->>BlendRequest:创建搅拌请求
end
Note right of BlendRequest: 给BP(散装工厂)和 <br> 相关者发送请求
BlendRequest->>TestRequest:创建测试请求
TestRequest-->>Lab:发送样品到实验室
```

### 搅拌和测试流程

```mermaid
sequenceDiagram

participant BlendRequest as 搅拌请求

box eService
	actor Dispatch as 调度
	actor Logistics as 后勤
	actor BulkerCrew as 散装工
	actor BPO as BPO(散装工厂操作员)
	participant BPBin as 散装工厂存储区
	participant RigBin as 井上平台存储区
	actor Lab as 实验室
	participant TestRequest as 测试请求
	participant BlendSample as 搅拌样本
	participant TestResult as 测试结果
end
BlendRequest->>BPO: 通知
BPO->>BPO: 确认, 搅拌  
BPO->>BlendSample: 提取样本
BPO->>Lab: 运送样本
alt 在租用场地存储搅拌物
	BPO->>Dispatch: 发送MTS(物料传递单)
	BPO->>Logistics: 发送MTS(物料传递单)
	Logistics->>BulkerCrew: 将水平运送至指定位置
	BulkerCrew->>RigBin: 将水泥运装到井上平台存储区
else 在本地存储搅拌物
	BPO->>BPBin: 将水泥存储在本地
end
Lab-->>TestRequest: 确认测试请求
Lab-->>BlendRequest: 确认样品配方
Lab->>TestResult: 运行测试
```

### 客户批准流程

```mermaid
sequenceDiagram

actor Client as 客户
participant RigJob as 钻井作业

box Sanjel
	actor Dispatch as 调度
	actor Logistics as 后勤
	actor Engineer as 工程师
	actor Lab as 实验室
	participant TestResult as 测试结果
end

Lab->>TestResult: 运行测试
alt 测试通过
	alt 需要客户批准
		TestResult-->>Dispatch:需要客户批准
		Dispatch->>Client: 请求批准测试结果
		Client->>Dispatch: 返回审批结果
		alt 客户批准
			Dispatch->>RigJob: 允许泵入
			Note right of Dispatch: 传达客户已批准结果
		else 客户未批准
			Dispatch->>Logistics: 传达客户未批准结果
			Logistics->>Engineer: 审查可回收性
		end
	else 不需要客户批准
		TestResult-->>RigJob: 允许泵入
	end
else 测试未通过
	Logistics->>Engineer: 审查可回收性
end
```

### 审查测试未通过的搅拌的可回收性

```mermaid
sequenceDiagram

box sanjel
	actor Logistics as 后勤
	actor Engineer as 工程师
	participant BlendRequest as 搅拌请求
end

Logistics->>Engineer: 审查可回收性
Note right of Logistics: 附搅拌请求的测试结果
Engineer->>Engineer: 分析并重新设计
alt 可回收
	Engineer->>BlendRequest: 修改程序, 更新搅拌设计
	Engineer->>Logistics: 确认搅拌方案
	alt 干搅拌
		Logistics->>Logistics: 重新搅拌流程
	else 预加水搅拌
		Engineer->>Logistics: 预加水搅拌流程
	end
	Logistics->>BlendRequest: 创建重新搅拌请求
else 不可回收
	Engineer->>Logistics: 通知搅拌不可回收
	Logistics->>Logistics: 废弃流程
	Logistics->>BlendRequest: 创建新的搅拌请求
end
BlendRequest->>BlendRequest: 常规流程
```

### 角色职责说明

En|zh|Description
---|---|---
Client|客户|甲方,钻井公司或施工公司
Engineer|工程师|
Sales|销售|在Sanjel公司售卖Sanjel水泥产品
Engineering|工程|
Operation|操作员|
Logistics|后勤|
accounting|会计|负责公司账务
Dispatch|调度|
Lab|实验室|
BulkerCrew|散装工|
BPO|散装工厂操作员|
ProductHaulBoard|产品运输看板|
RigJob|
ProductHaul|产品运输|
BlendRequest|搅拌请求|
TestRequest|测试请求|对水泥的各种指标进行测试，用以满足不同地层的固井服务
BPBin|散装工厂仓库|用来存储水泥的容器
RigBin|
BlendSample|搅拌样本|随机从搅拌过的水泥中抽取的样本，它可以代表搅拌过的水泥的各种指标
TestResult|测试结果|对水泥的各种指标的测试结果，它是检验水泥的质量是否符合要求的重要条件

### 集成和触发点

- Test Request creation 
  - Currently, test request is submitted from program. This may need to move to blend request creation. It will need to support multiple cuts/re-blend/prehydrate processes. Workflow? Maybe
- Blend Sample login
  - Blend sample data is available to populate blend sample list in Lab Database for the blend sample login process. Workflow?No
- Test Result Publish
  - Pass
    - RigJob testing status update. Workflow: Yes
    - Blend Request testing status update. Workflow: Yes
  - Fail
    - Engineer Approval Request Creation. Data model doesn't exist. New entity is needed.
- Client Approval Request
  - Blend Request blend testing status needs to be enhanced. Workflow: Yes
  - Client Approval Request Creation. Data model doesn't exist. New entity is needed.
- Client Approved
  - RigJob testing status update. Workflow: Yes
  - Blend Request testing status update. Workflow: Yes
- Client Decline
  - RigJob testing status update. Workflow: Yes
  - Blend Request testing status update. Workflow: Yes
  - Engineer Approval Request creation. Workflow: Yes

- Engineer Approved
  - Call Sheet blend update. Process TBD
  - Blend Request turn over
    - Prehydrate
    - Re-blend
- Engineer Decline
  - Blend Request testing status update. 
  - Blend dispose process TBD
  - New blend request creation.

- Blending progress within Test Request in Lab DB. Workflow: No



All trigger point may send out notification.

Approval form can be available on both a mobile notification and eService Applications.
