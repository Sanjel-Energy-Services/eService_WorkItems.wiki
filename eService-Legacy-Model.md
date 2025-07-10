# eService-Legacy-Model(eService旧模型)

## ClassDiagram

```mermaid

classDiagram

class CallSheet
class BlendSection
class BlendAdditiveSection
class TestRequestSection

CallSheet "1" *--> "*" BlendSection
BlendSection "1" *--> "*"BlendAdditiveSection
BlendSection "1" --> "1" TestRequestSection

```

## ErDiagram

```mermaid
erDiagram

direction TB

"CallSheet<br>调度单" }|..o{ "BlendSection<br>搅拌区域" : "<br>"
"BlendSection<br>搅拌区域" }|..o{ "BlendAdditiveSection<br>添加剂区域" : "<br>"
"BlendSection<br>搅拌区域" ||--|| "TestRequestSection<br>测试请求区域" : "<br>"
```

