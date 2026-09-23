## 2026

### Mini project 9 & Transmission2

<details><summary> Flush Enhancements & eServiceExpress Message Enhancements </summary>



**一、发布主题与迭代版本**
- 发布迭代：Mini project 9 & Transmission2
- 发布功能：
  - BlendFlush Enhancements
  - eServiceExpress Message Enhancements

**二、发布范围与版本清单**
| 子系统 | 发布版本 | 说明 | 打包链接 |
|---|---:|---|---|
| eProgram | 7.2.8.5 | 本次发布 | https://github.com/Sanjel-Energy-Services/SanjelClientSolutionTool/actions/runs/35728536325 |
| SanjelEService | 7.3.7.4 | 与 WCF 同步 | https://github.com/Sanjel-Energy-Services/SanjelEService/actions/runs/35736672792 |
| SanjelEService.WCF | 7.3.7.4 | 与 SanjelEService 同步 | https://github.com/Sanjel-Energy-Services/SanjelEService/actions/runs/35736672792 |
| eServiceOnline | 7.3.8.0 | 与核心组并行同发 | https://github.com/Sanjel-Energy-Services/eServiceOnline/actions/runs/35732713341 |
| eServiceOnline.API | 7.3.8.0 | 依赖核心组，需同发 | https://github.com/Sanjel-Energy-Services/eServiceOnline/actions/runs/35732713341 |
| eServiceCloud | 7.4.0 | 与核心组并行同发 | https://github.com/Sanjel-Energy-Services/eServiceCloud/actions/runs/35732278191 |
| eServiceExpress | 2.1.5.2 | 与消息组同发 | https://github.com/Sanjel-Energy-Services/eServiceExpress/actions/runs/35732438941 |
| SanjelMessaging - PlcMessaging.Server | 1.0.14.0 | 依赖 eServiceExpress，需同发 | https://github.com/Sanjel-Energy-Services/SanjelMessaging/actions/runs/35735721325 |
| SanjelMessaging - ExpressMessaging_Server | 1.0.14.0 | 本次无变更，可不部署 | https://github.com/Sanjel-Energy-Services/SanjelMessaging/actions/runs/35735721325 |

**三、依赖关系（功能/数据依赖）**

```mermaid
flowchart LR
  WCF[SanjelEService.WCF]
  EPROG[eProgram]
  ESVC[SanjelEService]
  EON[eServiceOnline]
  EAPI[eServiceOnline.API]
  ECLOUD[eServiceCloud]
  EEXP[eServiceExpress]
  MSG[PlcMessaging.Server]

  WCF --> EPROG
  WCF --> ESVC
  EPROG --> ESVC
  ESVC <--> EON
  EON --- ECLOUD
  ESVC --> EAPI
  EON --> EAPI
  ECLOUD --> EAPI
  ESVC <--> EEXP
  EEXP --> MSG
```


**四、发布次序**

1. SanjelEService.WCF 7.3.7.4

2. eProgram 7.2.8.5

3. 
 - SanjelEService 7.3.7.4
 - eServiceOnline 7.3.8.0
 - eServiceCloud 7.4.0
 
4. eServiceOnline.API 7.3.8.0

5. 
 - eServiceExpress 2.1.5.2
 - SanjelMessagingg(PlcMessaging.Server)1.0.14.0

</details>