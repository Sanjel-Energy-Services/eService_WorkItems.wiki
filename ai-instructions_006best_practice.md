# 使用Ai编程的最佳实践之模式编程

## 提炼实现模式/模板

可以直接使用ai提炼，以下为示例提示词

```promp
请帮我把全部的有关 xxx 全部相关的代码文件和相关的代码行都找出来
```

```promp
请按照以上分析的结果，生成一个 copilot 可以用的 agent.yaml，使用的模板文件 Templates ，对应的 input.json 文件，和提示词文件。
我希望可以通过修改参数的方法让这些组合可以生成其它类似的代码。
```

## 修改模板

```promp
ai/agent-adjust-blend-amount/Templates 中缺少 src/app/Sanjel.eServiceCloud.Blazor/Pages/BulkPlant/BulkPlantBinPanelMenuBuilder.cs 的修改部分
```
