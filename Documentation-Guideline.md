Sanjel implements business applications based on one unified domain model. The documentation is critical to help stakeholders to understand the context of problem domain. It also critical for developers to jump in for troubleshooting and making improvement. On another side, the documentation helps all stakeholders to communicate in "Same Language".

The development process following Rathional Unified Process and adopts Agile development practices. The documentation system consists of following sections:

- Raw Requirement. This is the original documentation from end user, it describes the problems or benifits, and the ideas for demands and improvements.
- Business Process Diagram. This is in the format of UML Activity Diagram, normally people knows it as Flowchart. Normally we will describe the current process and future process to understand the changes needed to satisfy the requirements.
- Domain Model Diagram. This is a conceptual model of business entities and relationships. It is in the format of UML Class Diagram.
- System Collaboration Diagram. This is in the format of UML Sequence Diagram and applies new idea of Everything Collaborate. It describles the interactions among system/entities/people to achieve the value a system will deliver. 
- Test Case. This details the steps and mocked data to verify the new process and system behaviors.

The last four pieces of documentation are the four different perspectives describe the solution to raw requirement.



At Sanjel, we continue to evolve our applications since they were built. This is the beauty of Model Driven Development. The applications are in different age but working as one. Some of them are stepping into retirement and new ones are coming with modern technologies. Currently, following repositories are in use to host all applications.

- [eService_WorkItems](https://github.com/Sanjel-Energy-Services/eService_WorkItems/wiki)

This is the root of  Sanjel business applications documentation. Following documentations can be found here.

1. Sanjel Application Architecture
2. Sanjel Development Process
3. Application Delivery Process
4. Top Level Sanjel Business Model
5. Technical Guidelines



- [eServiceMDM](https://github.com/Sanjel-Energy-Services/eServiceMDM)

This is the domain model solution generate by Metametacube.com(MMC) provided by Metashare Inc. SanjelData model is maintained in MMC and the solution is automatically generated upon the model update. Following components are in the solution.

    1. SanjelData.Entities: Domain model definitions. It is published as a Nuget Package in Sanjel Nuget store.
    2. SanjelData.Dao: Data access layer. It can be customized as needed for query performance improvement. It is published as two Nuget Packages in Sanjel Nuget store.
    3. SanjelData.Service: Service layer to provide a way for application to access SanjelData database. It aggregates the data object automatically based on business entities' relationship. It can be customized as needed for special requirements over standard methods. It is published as two Nuget Packages in Sanjel Nuget store.
    4. SanjelData.Web: A default web application to manage the data in SanjelData database with a direct mapping from domain model.
    5. SanjelData.WebApi: A default web application to provide RESTful API for third party applications' integration.



In eServiceMDM wiki, following documents can be found here

1. Top level Sanjel business model and 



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


