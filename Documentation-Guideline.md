Sanjel implements business applications based on one unified domain model. The documentation is critical to help stakeholders to understand the context of problem domain. It also critical for developers to jump in for troubleshooting and making improvement. On another side, the documentation helps all stakeholders to communicate in "Same Language".



## Software Development Methodology used in Sanjel Software Development



The development process following Rational Unified Process and adopts Agile development practices. The documentation system consists of following sections:

- Raw Requirement. This is the original documentation from end user, it describes the problems or benifits, and the ideas for demands and improvements.
- Business Process Diagram. This is in the format of UML Activity Diagram, normally people knows it as Flowchart. Normally we will describe the current process and future process to understand the changes needed to satisfy the requirements.
- Domain Model Diagram. This is a conceptual model of business entities and relationships. It is in the format of UML Class Diagram.
- System Collaboration Diagram. This is in the format of UML Sequence Diagram and applies new idea of Everything Collaborate. It describes the interactions among system/entities/people to achieve the value a system will deliver. 
- State Machine Diagram. This is in the format of UML State Machine Diagram. It describe the entities' conditions when collaboration happens.
- Test Case. This details the steps and mocked data to verify the new process and system behaviors.

The last four pieces of documentation are the four different perspectives describe the solution to raw requirement.



## Sanjel Application Document and Codebase Layout



At Sanjel, we continue to evolve our applications since they were built. This is the beauty of Model Driven Development. The applications are in different age but working as one. Some of them are stepping into retirement and new ones are coming with modern technologies. Currently, following repositories are in use to host all applications.

- [eService_WorkItems](https://github.com/Sanjel-Energy-Services/eService_WorkItems/wiki)

This is the root of  Sanjel business applications documentation. Following documentations can be found here.

1. Sanjel Application Architecture
2. Sanjel Development Process
3. Application Delivery Process
4. Sanjel Business Model Documentation
5. Technical Guidelines



## Sanjel Application Repositories



- [eServiceMDM](https://github.com/Sanjel-Energy-Services/eServiceMDM)

This is the domain model solution generate by Metametacube.com(MMC) provided by Metashare Inc. SanjelData model is maintained in MMC and the solution is automatically generated upon the model update. Following components are in the solution.

    1. SanjelData.Entities: Domain model definitions. It is published as a Nuget Package in Sanjel Nuget store.
    2. SanjelData.Dao: Data access layer. It can be customized as needed for query performance improvement. It is published as two Nuget Packages in Sanjel Nuget store.
    3. SanjelData.Service: Service layer to provide a way for application to access SanjelData database. It aggregates the data object automatically based on business entities' relationship. It can be customized as needed for special requirements over standard methods. It is published as two Nuget Packages in Sanjel Nuget store.
    4. SanjelData.Web: A default web application to manage the data in SanjelData database with a direct mapping from domain model.
    5. SanjelData.WebApi: A default web application to provide RESTful API for third party applications' integration.



- [SanjelLibrary](https://github.com/Sanjel-Energy-Services/SanjelLibrary) 



- [SanjelCommonLibrary](https://github.com/Sanjel-Energy-Services/SanjelCommonLibrary/wiki)



- [SanjelEService](https://github.com/Sanjel-Energy-Services/SanjelEService/wiki)



- [SanjelClientSolutionTool](https://github.com/Sanjel-Energy-Services/SanjelClientSolutionTool)



- [eServiceOnline](https://github.com/Sanjel-Energy-Services/eServiceOnline)



- [DigitalResourceBoard](https://github.com/Sanjel-Energy-Services/DigitalResourceBoard/wiki)



- [eServiceCloud](https://github.com/Sanjel-Energy-Services/eServiceCloud/wiki)



- [eServiceExpress](https://github.com/Sanjel-Energy-Services/eServiceExpress)



- [SanjelMessaging](https://github.com/Sanjel-Energy-Services/SanjelMessaging/wiki)



- [LocalDataManager](https://github.com/Sanjel-Energy-Services/LocalDataManager/wiki)



- [LabDatabase](https://github.com/Sanjel-Energy-Services/LabDatabase/wiki)



- [Job Design](https://github.com/Sanjel-Energy-Services/JobDesign/wiki)



## Sanjel Application Documentation Structure

Sanjel application documents will be moved to eService_WorkItems  code repository. It will help to feed in AI as an integrated collection. All application repositories can reference these documents by  hyperlinks. 



### Folder Hierarchy

The folder hierarchy follows Sanjel Business Process breakdowns. It can be refactored and extended as our cognitive grasp of the processes continues to evolve.



```mermaid
graph TD
    Process["📁 /Process"]
    Process --> mainmd["📄 Main.md"]
    Process --> Processmd["📄 Process.md"]
    Process --> domainmodel["📄 Domain Model.md"]
    Process --> Collaboration["📄 Collaboration.md"]
    Process --> Statemachine["📄 State Machine.md"]
    Process --> Testcase["📁 Test Case"]
    Testcase --> Testcase1["📄 Test case 1.md"]
    Testcase --> Testcase2["📄 Test case 3.md"]
    Process --> Artifacts["📁 Artifacts"]
    Artifacts --> Requirement["📁 Requirement"]
    Artifacts --> Analysis["📁 Analysis"]
    Artifacts --> UIMock["📁 UI Mockup"]
    Artifacts --> SampleData["📁 Sample Data"]
    Artifacts --> Others["📁 Other Documents"]
    Process --> subprocess["📁 sub process"]
    subprocess --> subprocess1["📁 sub-process 1"]
    subprocess --> subprocess2["📁 sub-process 2"]

```

### Naming Convention

- Key model files
  - Main.md - Describe the mission of this progress, user story, and process description.
  - Process.md - Describe the business process for current domain. (Activity Diagram)
  - Domain Model.md - Describe the entities identified in current process scope which will collaborate together. (Class Diagram)
  - Collaboration.md - Describe the boundary and collaboration sequences to fulfill the duty of current process. (Sequence Diagram)
  - State Machine.md - Describe the entities' condition changes in this process scope.(State Machine Diagram)
- Sub folders
  - Test Case - All test cases verify the implementations within current scope.  
  - Artifacts -Contains all documents supplied and generated during analysis phase. It may covers the sub process needs.
    - Requirements - The raw requirements from business stakeholder, vision document from management.
    - Analysis
    - UI Mockup
    - Sample Data
    - Other Documents. Can be multiple folders if needed.
  - Sub Process - Contains the sub processes identified within this scope. The folder structure under sub process follows same naming convention as this documented.
    - Sub Process 1
    - Sub Process 2



### Unique Identifier Coding

To align and link the document and model properly when the model grows bigger, we would like to maintain a UID for everything modeling artifacts. 



- Start with the type of artifact
  - I - Process Identifier
  - P - Process Diagram
  - T - Test Case
  - C - Collaboration Diagram
  - S - State Machine Diagram
  - M - Domain Model Diagram
- Following by process depth coding sequence number. Each depth, we will use two digits hexadecimal. The maximum sub process with in a main process is 256
- There is no depth limit, however, we should not break down the process too small.
- Every part of coding separates by "-".
- Last part of the identifier is a decimal sequence number. It can be the sequence number in the same process not breakdown further.
- Evolution. Once the new sub processes identified. The artifacts which may be adjust its location. The original one should be kept as a reference to link down.



Example.

We have a process called "Haul Blend from Bulk Plant Bin". It may reside under Product Haul Process but no break down to sub process further. 

Its process identifier may be : I-0a-ab-002
