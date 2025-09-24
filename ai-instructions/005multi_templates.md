# Generate Codes Widh Copilot

## 配置文件

ai/inputs.json

```json
{
	"FeatureName": "SanjelAiA123TestSync",
	"P1Path": "src/app/Sanjel.eServiceCloud.Core/Services/SanjelAiTestService.cs",
	"P2Path": "src/app/Sanjel.eServiceCloud.Core/Generated/SanjelAiTestSyncRegistry.cs",
	"GenerateP2": true,
	"EnableA4": true,
	"Overwrite": false,
	"DryRun": false
}
```

## 中文提示词

请读取文件 ai/inputs.json，
使用 .copilot/multi_feature_agent.yaml 的动作定义：
对 P1 (P1Path) 应用 a1、a2（插入或更新自动标记区域），
对 P2 (P2Path) 在 GenerateP2=true 时创建/确保 a3 区域，
并在 EnableA4=true 时添加/更新 a4 区域。
使用 .copilot/Templates/Multi 目录中对应模板替换内容，
保持幂等（已有 // <auto:..:start> 则只替换内部）。
执行 DryRun=false 真正写入文件。
最后列出修改文件路径。

## Prompt In English

Read ai/inputs.json and apply multi_feature_agent:
- a1,a2 to P1 file (idempotent region replace)
- a3 create/ensure P2 if GenerateP2=true
- a4 patch P2 if EnableA4=true
Use templates from .copilot/Templates/Multi
Output modified file list.