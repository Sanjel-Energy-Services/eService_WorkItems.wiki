## 2026

### Mini project 9 & Transmission2

<details><summary> <b>Flush Enhancements & eServiceExpress Message Enhancements</b> </summary>

<br/>

**一、发布迭代版本**
- 发布迭代：Mini project 9 & Transmission2
- 发布功能：
  - BlendFlush Enhancements
  - eServiceExpress Message Enhancements

**二、发布范围与版本**

| 阶段 | 子系统 | 版本 | 说明 | 打包链接 |
|---|---|---|---|---|
| **Phase 1** |  |  |  |  |
|  | SanjelEService.WCF | 7.3.7.4 | 基础服务先发 | https://github.com/Sanjel-Energy-Services/SanjelEService/actions/runs/35736672792 |
|  | eProgram | 7.2.8.5 | 依赖 SanjelEService.WCF | https://github.com/Sanjel-Energy-Services/SanjelClientSolutionTool/actions/runs/35728536325 |
|  | SanjelEService-AVD | 7.3.7.4 | 与 Online/Cloud 同阶段并行发布 | https://github.com/Sanjel-Energy-Services/SanjelEService/actions/runs/35736672792 |
|  | eServiceOnline | 7.3.8.0 | 与 SanjelEService-AVD/eServiceCloud 同阶段并行发布 | https://github.com/Sanjel-Energy-Services/eServiceOnline/actions/runs/35732713341 |
|  | eServiceCloud | 7.4.0 | 与 SanjelEService-AVD/eServiceOnline 同阶段并行发布 | https://github.com/Sanjel-Energy-Services/eServiceCloud/actions/runs/35732278191 |
|  | eServiceOnline.API | 7.3.8.0 |  | https://github.com/Sanjel-Energy-Services/eServiceOnline/actions/runs/35732713341 |
| **Phase 2** |  |  |  |  |
|  | eServiceExpress | 2.1.4.25+ | 依赖旧版本 SanjelMessaging |  |
| **Phase 3** |  |  |  |  |
|  | SanjelMessaging(PlcMessaging_Server) | 1.0.14.0 | 新服务器部署 | https://github.com/Sanjel-Energy-Services/SanjelMessaging/actions/runs/35735721325 |
|  | SanjelMessaging(ExpressMessaging_Server) | 1.0.14.0 | 新服务器部署 | https://github.com/Sanjel-Energy-Services/SanjelMessaging/actions/runs/35735721325 |
|  | SanjelMessaging(Mqtt Installers Setup) | 1.0.10.1 | 新服务器部署 | https://github.com/Sanjel-Energy-Services/SanjelMessaging/actions/runs/35735721325 |
| **Phase 4** |  |  |  |  |
|  | SanjelEService | 7.3.7.4 | 与新版本 eServiceExpress(2.1.5.2+) 同步发布 | https://github.com/Sanjel-Energy-Services/SanjelEService/actions/runs/35736672792 |
|  | eServiceExpress | 2.1.5.2+ | 依赖新服务器 SanjelMessaging | https://github.com/Sanjel-Energy-Services/eServiceExpress/actions/runs/35732438941 |


**三、依赖关系（功能/数据依赖）**

```mermaid
flowchart LR
  WCF[SanjelEService.WCF]
  EPROG[eProgram]
  ESVC[SanjelEService]

  EON[eServiceOnline]
  ECLOUD[eServiceCloud]
  EEXP[eServiceExpress]

  EAPI[eServiceOnline.API]
  LAB[LabDataBase]
  MSG[PlcMessaging.Server]

  WCF --> EPROG
  WCF --> ESVC
  EPROG --> ESVC

  ESVC <--> EON
  ESVC <--> ECLOUD
  EON --> ECLOUD

  EON --> LAB
  ECLOUD --> LAB

  ESVC <--> EEXP
  EEXP --> MSG
```



</details>