# Sanjel-Enterprise-Model

![SanjelApplicationStack-ApplicationStack](./imgs/sanjel_application_stack.jpg)


- Application Status
	- eProgram
	- eService Cloud
	- eService Online
	- Lab Database
	- TODO:

> 尝试使用框图绘制

mermaid的框图还有一些问题，特别是嵌套的group的列宽问题。

```mermaid
block-beta

%% columns 14
%% block:table001:12
	columns 1
	block:table001row001:1
		columns 6
		Bidding("Bidding") Planning("Planning") Booking("Booking") Preparation("Preparation") Execution("Execution") PJ("Post Job")
		class Bidding,Planning,Booking,Preparation,Execution,PJ color0
		classDef color0 fill:#fff,color:#000

		eProgram("eProgram")
		space
		eService1("eService")
		eService2("eService")
		eService3("eService")
		OVPP("OVPP")
		class eProgram,eService1,eService2,eService3 color1
		class OVPP color5

		JD("Job Design")
		DRB("Digital Resource
	Board")
		EO("eService Online")
		EOEC("eService Online & Cloud")
		EC("eService Cloud")
		AX("AX")
		class JD color2
		class JD,DRB,EO,EOEC,EC color1
		class AX color3

		LD1("Lab Database")
		space:2
		LD2("Lab Database")
		EE("eService Express")
		Score("SCORE")
		class LD1,LD2,EE color1
		class Score color3

		Cempo("Cempo+")
		space:2
		BPAVS("BPAVS")
		DC("Data Collector")
		ADP("ADP")
		class Cempo,ADP color3
		class BPAVS,DC color4

		%% SM("Security Management")
		%% SMDM1("Sanjel Master Data Management")
		%% SMDM2("Sanjel Master Data Management")
		%% SMDM3("Sanjel Master Data Management")
		%% SMDM4("Sanjel Master Data Management")
		%% SMDM5("Sanjel Master Data Management")
		%% SDM1("Sanjel Domain Model")
		%% SDM2("Sanjel Domain Model")
		%% SDM3("Sanjel Domain Model")
		%% SDM4("Sanjel Domain Model")
		%% SDM5("Sanjel Domain Model")
		%% SDM6("Sanjel Domain Model")
		%% class SM,SMDM1,SMDM2,SMDM3,SMDM4,SMDM5,SDM1,SDM2,SDM3,SDM4,SDM5,SDM6 color1
	end
%% end

%% DW("D\na\nt\na\n \nW\na\nr\ne\nh\no\nu\ns\ne")
%% class DW color1
%% PAR("P\no\nw\ne\nr\n \nA\nu\nt\no\nm\na\nt\ne\n \nR\ne\np\no\nr\nt\n \n&\n \nB\nI")
%% class PAR color5

classDef color1 fill:#74223c,color:#fff
classDef color2 fill:#006600,color:#fff
classDef color3 fill:#3333ff,color:#fff
classDef color4 fill:#b5739d,color:#fff
classDef color5 fill:#67ab9f,color:#fff
classDef color6 fill:#fff2cc,color:#5a2e27
```

```mermaid
block-beta
columns 6
SM("Security Management")
SMDM("Sanjel Master Data Management"):5

class SM,SMDM color1
classDef color1 fill:#74223c,color:#fff
classDef color2 fill:#006600,color:#fff
classDef color3 fill:#3333ff,color:#fff
classDef color4 fill:#b5739d,color:#fff
classDef color5 fill:#67ab9f,color:#fff
classDef color6 fill:#fff2cc,color:#5a2e27
```

```mermaid
block-beta
columns 9
SDM("Sanjel Domain Model"):9

class SDM color1
classDef color1 fill:#74223c,color:#fff
classDef color2 fill:#006600,color:#fff
classDef color3 fill:#3333ff,color:#fff
classDef color4 fill:#b5739d,color:#fff
classDef color5 fill:#67ab9f,color:#fff
classDef color6 fill:#fff2cc,color:#5a2e27
```

```mermaid
block-beta
Color1("Windows Technology")
Color2("Excel Based")
Color3("Third Party")
Color4("LabVIEW Based")
Color5("Power Platform Based")
Color6("Planned/Developing")

class Color1 color1
class Color2 color2
class Color3 color3
class Color4 color4
class Color5 color5
class Color6 color6
classDef color1 fill:#74223c,color:#fff
classDef color2 fill:#006600,color:#fff
classDef color3 fill:#3333ff,color:#fff
classDef color4 fill:#b5739d,color:#fff
classDef color5 fill:#67ab9f,color:#fff
classDef color6 fill:#fff2cc,color:#5a2e27
```

- 当前应用的状态

	- eProgram
	- eService Cloud
	- eService Online
	- Lab Database
	- TODO:
