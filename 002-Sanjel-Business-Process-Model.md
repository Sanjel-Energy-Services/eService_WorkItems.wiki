# High Level(最高级别)

## Client vs Sanjel(客户与Sanjel)

```mermaid
sequenceDiagram
box Oil & Gas Industry
	actor Client as Client<br>客户
	actor Sanjel
end
Client->>Sanjel: Cementing Service Invitation<br>固井服务邀请
Sanjel->>Client: Service Proposal & Bidding<br>服务提案与投标
Client->>Sanjel: Bidding Result<br>投标结果
Client->>Sanjel: Cementing Service Request<br>固井服务请求
Sanjel->>Sanjel: Perform Cementing Service<br>执行固井服务
Sanjel->>Client: Service Report & Invoice<br>服务报告与发票
Client->>Sanjel: Make Payment<br>付款
Sanjel->>Sanjel: Post Job Analisys<br>工作后分析
```

# Sanjel Internal Flow(Sanjel 内部流程)

## Service Proposal & Bidding(服务提案与投标)

```mermaid
sequenceDiagram
	actor Client as Client<br>客户

box Sanjel
	actor Sales as Sales<br>销售
	actor Engineering as Engineering<br>工程
	actor Operation as Operation<br>经营
	actor Logistics as Logistics<br>后勤
	actor accounting as Accounting<br>会计
end
Client->>+Sales: Cementing Service Invitation<br>固井服务邀请
Sales->>+accounting: Credit Checking<br>信用检查
accounting-->>-Sales: Credit Result<br>信用结果
Sales->>+Engineering: Request Job Design<br>请求作业设计
Engineering -->>-Sales: Job Design<br>作业设计
Sales->>Sales: Prepare Job Proposal & Bid<br>准备工作提案与投标
Sales->>Sales: Sales Forecast<br>销售预测
Sales-->>-Client: Service Proposal & Bid<br>服务提案与投标
```

## Bidding Result(投标结果)

```mermaid
sequenceDiagram
	actor Client as Client<br>客户

box Sanjel
	actor Sales as Sales<br>销售
	actor Engineering as Engineering<br>工程
	actor Operation as Operation<br>经营
	actor Logistics as Logistics<br>后勤
	actor accounting as Accounting<br>会计
end

Client->>+Sales: Bidding Result<br>通知投标结果
alt Won中标
	Sales->>Operation: Notify<br>通知
	Operation->>Operation: Operation Forecast<br>运营预估
	Operation->>Operation: Resource Planning<br>资源计划
	Operation->>Logistics: Notify<br>通知
	Logistics->>Logistics: Material Forecast<br>物料预估
else Lost失标
	Sales->>Sales: Archive Proposal<br>归档提案
end
```

## Cementing Service Request(固井服务请求)

```mermaid
sequenceDiagram
	actor Client as Client<br>客户

box Sanjel
	actor Operation as Operation<br>操作
	actor Logistics as Logistics<br>后勤
	actor accounting as Accounting<br>会计
end
Client->>Operation: Cementing Service Request<br>固井服务请求
Operation->>Operation: Find Program<br>查找程序
Operation->>Client: Request Job Info Confirmation<br>请求作业信息确认
Client-->>Operation: Confirm Job Infomation<br>确认作业信息
Operation->>Operation: Create Call Sheet<br>创建调度单
Operation->>Operation: Plan Crew<br>人员规划
Operation->>Operation: Plan Equipment<br>设备规划
Operation->>Operation: Plan Material<br>物料规划
Operation-->>Logistics: Notify<br>通知
Logistics->>Logistics: Prepare Material<br>物料准备
Logistics->>Logistics: Deliver Material<br>物料配送
```

## Deliver Material(物料运输)

```mermaid
sequenceDiagram
	actor Logistics as Logistics<br>后勤

box Product Haul System
	participant ProductHaulBoard as ProductHaulBoard<br>产品运输看板
end
Logistics->>ProductHaulBoard: Schedule Product Haul<br>计划产品运输
Logistics->>ProductHaulBoard: View Product Haul<br>查看产品运输
Logistics->>ProductHaulBoard: Re-Schedule Product Haul<br>重新计划产品运输
Logistics->>ProductHaulBoard: Cancel Product Haul<br>取消产品运输
```

## Pre-Job Blend Tesitng Process Breakdown(搅拌测试前置流程分解)

### Blend Request Process(搅拌请求流程)

```mermaid
sequenceDiagram
actor Client as Client<br>客户
box Sanjel
	actor Dispatch as Dispatch<br>调度
	actor Logistics as Logistics<br>后勤
	actor BulkerCrew as BulkerCrew<br>散装运输车组
	actor Engineer as Engineer<br>工程师
	participant RigJob as RigJob<br>钻井作业
	participant ProductHaul as ProductHaul<br>产品运输看板
	participant BlendRequest as BlendRequest<br>搅拌请求
	participant TestRequest as TestRequest<br>测试请求
	actor Lab as Lab<br>实验室
end
Client->>Dispatch: Send Job Request<br>发送作业请求
Dispatch->>RigJob: Comfirm a Job<br>确认作业
RigJob-->>Logistics: Need a blend<br>发出需要搅拌通知
alt Store Blend on lease<br>在租用场地存储搅拌物
	Logistics->>ProductHaul:Schedule a product haul<br>计划运输
	ProductHaul->>BlendRequest:CreateBlendRequest<br>创建搅拌请求
else Store Blend in district<br>在本地存储搅拌
	Logistics->>BlendRequest:CreateBlendRequest
end
Note right of BlendRequest: Send notification to BP and stake holders<br>给BP(散装工厂)和相关者发送请求
BlendRequest->>TestRequest:Create Test Request<br>创建测试请求
TestRequest-->>Lab:Send to Lab<br>发送给实验室
```

### Blending and Testing Process(搅拌和测试流程)

```mermaid
sequenceDiagram
box eService
	actor Dispatch as Dispatch<br>调度
	actor Logistics as Logistics<br>后勤
	actor BulkerCrew as Bulker Crew<br>散装运输车组
	participant BlendRequest as Blend Request<br>搅拌请求
	actor BPO as BPO<br>散装工厂操作员
	participant RigBin as Rig Bin<br>井上平台水泥罐
	participant BPBin as BP Bin<br>散装工厂水泥罐
	participant TestRequest as Test Request<br>测试请求
	participant BlendSample as Blend Sample<br>搅拌样本
	actor Lab as Lab<br>实验室
	participant TestResult
end
BlendRequest->>BPO: Notify<br>通知
BPO->>BPO: Confirm, Blend<br>确认，开始搅拌
BPO->>BlendSample: Sample cement<br>取样
BPO->>Lab: Ship Sample<br>发送样品
alt Store Blend on lease<br>在租用地存储水泥
	BPO->>Dispatch: Send MTS<br>发送MTS(物料传递单)
	BPO->>Logistics: Send MTS<br>发送MTS(物料传递单)
	Logistics->>BulkerCrew: Track cement to Location<br>水泥运输
	BulkerCrew->>RigBin: Load Blend to Rig Bin<br>运送水泥到井上
else Store Blend in district<br>在本地存储水泥
	BPO->>BPBin:Load Blend To BP Bin<br>将水泥存储在本地水泥罐
end
Lab-->>TestRequest: Confirm Test Request<br>确认测试请求
Lab-->>BlendRequest: Confirm Sample Recipe<br>确认样本配方
Lab->>TestResult:Run Test<br>运行测试
```

### Client Approval Process(客户批准流程)

```mermaid
sequenceDiagram
actor Client as Client<br>客户
box Sanjel
	actor Dispatch as Dispatch<br>调度
	actor Logistics as Logistics<br>后勤
	actor Engineer as Engineer<br>工程师
	participant RigJob as Rig Job<br>钻井作业
	actor Lab as Lab<br>实验室
	participant TestResult as Test Result<br>测试结果
end

Lab->>TestResult:Run Test<br>运行测试
alt Pass<br>测试通过
	alt Client Approval Required<br>需要客户批准
		TestResult-->>Dispatch:Client Approval Required<br>需要客户批准
		Dispatch->>Client: Send Test Result for Approval<br>请求批准测试结果
		Client->>Dispatch: Return approval decision<br>返回审批结果
		alt Client Approved<br>客户批准
			Dispatch->>RigJob:Designate to approve to Pump<br>允许泵入
			Note right of Dispatch: Communicate client approval<br>传达客户已批准结果
		else No<br>客户未批准
			Dispatch->>Logistics:Communicate client decline<br>传达客户未批准结果
			Logistics->>Engineer: Review for salvageability<br>审查可回收性
		end
	else No<br>不需要客户批准
		TestResult-->>RigJob:Designate to approve to Pump<br>允许泵入
	end
else Fail
	Logistics->>Engineer: Review for salvageability<br>审查可回收性
end
```

### Review fail blend salvageability(审查测试未通过的搅拌的可回收性)

```mermaid
sequenceDiagram
box Sanjel
	actor Logistics as Logistics<br>后勤
	actor Engineer as Engineer<br>工程师
	participant RigJob as Rig Job<br>钻井作业
	participant BlendRequest as Blend Request<br>搅拌请求
end
Logistics->>Engineer: Review for salvageability<br>审查可回收性
Note right of Logistics: Blend Request Test Result<br>附搅拌请求的测试结果
Engineer->>Engineer: Analyze and Redesign<br>分析并重新设计
alt Savageable可回收
	Engineer->>RigJob:Revise Program, Update Blend<br> 修改程序, 更新搅拌设计
	Engineer->>Logistics: Confirm Course of action<br>确认搅拌方案
	alt Dry Blend干搅拌
		Logistics->>Logistics: Re-blend process<br>重新搅拌流程
	else Prehydrate预加水搅拌
		Engineer->>Logistics: Prehydrate process<br>预加水搅拌流程
	end
	Logistics->>BlendRequest: Create Re-blend request<br>创建重新搅拌请求
else No不可回收
	Engineer->>Logistics:Notify the blend not Savageable<br>通知搅拌不可回收
	Logistics->>Logistics: Disposal process<br>废弃流程
	Logistics->>BlendRequest:Create new blend request<br>创建新的搅拌请求
end
BlendRequest->>BlendRequest: Regular process<br>常规流程
```

### Integration and trigger Points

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
