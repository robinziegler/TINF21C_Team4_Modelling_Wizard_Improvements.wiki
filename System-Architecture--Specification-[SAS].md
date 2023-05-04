**Change History**

| **Version** | **Date** | **Author** | **Comment** |
| --- | --- | --- | --- |
| 0.1 | 13.10.2022 | Fabian Kreuzer | created |
| 0.2 | 16.10.2022 | Nils Hoffmann | Added points 1-3 |
| 0.3 | 18.10.2022 | Nils Hoffmann | Rework of some chapters |
| 1.0 | 20.10.2022 | Fabian Kreuzer | Visual updates |
| 1.1 | 13.04.2023 | Fabian Kreuzer | New Version Start |
| 1.2 | 20.04.2023 | Fabian Kreuzer | System Design |
# Introduction

_This project targets the improvement and debugging of an existing standalone application which was based on a plugin for the AutomationML editor. This includes modifications on the existing "Easy/Advanced mode" functionality and the "Import" option. Also, improvements on the general usability and user-friendliness are intended in the events of this project. Furthermore, there are multiple cases where it is planned to fix bugs and errors_

## Glossar

_ **AML** _ _Automation mark-up Language is an open standard data format for storing and exchanging plant planning data._

**AMLX** AML Package to store also not AML files in one package.

**CAX** File format of AML Device files.

**C#** High level language often used for programming

_ **GUI** __Graphical User Interface_

_ **.NET** _ _The .NET Framework is a software development and runtime environment developed by Microsoft for Microsoft Windows._

**AML DD** AML Device Description

**GSD** General Station Description, data format for Profibus and Profinet devices.

_ **IODD** _ _IO Device Description describes the sensors and other participants in an IO-Link network._

# System Overview

The system is currently a standalone application for Windows 10 or higher. It might be usable on prior Windows versions but it is nether testet nor intended as the support for these versions has already runn out.

## System Environment

The standalone application can only be accessed via Windows, as this operating system is used as the platform. The application can be installed and the graphical user interface can be used via this platform.

## Software Environment

For the standalone application to work, you need at least version 4.5 of the .Net framework, as C# was used developing it. This version of the framework is available from the "Windows Vista" operating system variant onwards. The application can be started either by first instaling, via the current published installer and then starting the finished .exe application or running the source code in Microsoft Visual Studio. 

## Modifiability

Since the programme is open source and publicly viewable, it can be extended by anyone. This is important if any use cases or issues arise in the future. Therfore we tried or best to keep or Naming consistent and not to overcomplicate or code. Also we commented all more Complex Code blocks to Further increse the Modifiability.

## Code Quality

Code quality is one of the most important aspect when it comes to software that is being developed further and may come from different developers. For this reason, we have made it our mission to address and improve the problem of code quality. To maintain a certain standard, we have agreed on certain conventions:

- Commenting on sections of code that are not clearly understandable in order to explain the implemented idea to others
- Programming paradigms and programming principles that make the code easy to understand, such as one main function per file and a sensible folder structure.
- In general the source code should be compliant with the common "Clean Code" guidelines

These lead to the point that the code is indented uniformly to improve readability and comprehension. Furthermore, the program is divided into modules that can then be imported and used. Otherwise, you run the risk of having to write duplicate code. In addition, it is our responsibility to write documentation that records which ideas have been implemented and how, so that the existing functions are easier to understand for future developments and can be built upon.

# Architectural Concept

We used WinUI3 to implement a new and more Modern Style of the projekt. WinUI3 needs a different structure than the old Project so we decidet to totaly overhall the System Architecture. While doing this we also decided to rewrite most of the code and make a more Object orientet approatch than it was seen in the Older Project. Because of these reasons we neded to totaly overhall the code but, we will try to imlement all the previusly implemented funktions. Sincw in the previus project these funktions are mostly working poorly or not working at all, we will give or best to improve them. Based on the time limetations we certanly will not be able provide a finished Prodoct with all the nessesary functions to make it market ready. We will focus to have everything working what is needed to show of or new Usability concept and improfed GUI. Thats why while desining the Arcetecture we concentrated on a understandable and logic System, so that other teams affter us have an easyer time finishing these functionalitys. 

## Architectural Model

The Application is now desinged based on the Views and pages given By WinUI3. We tried or best to seperate the functions of the Ui and processes so that its easyer to find what is going on. Therfore we decidet to Seperat it in or folder Structure. We now have Views, with all the WinUI3 Pages, processes with all or Static functions, the user can trigger via elements in the GUI and finaly we have Objects, whith all the divverent Object models we needed. (bild of file struc To be implemented here) A particurlary improtant object is the Instances Object witch is a Internal Object, it saves the currently loaded file one could say it is the drive of or programm. 

![image](https://user-images.githubusercontent.com/96117483/200802884-4a770bc7-574e-4739-b92d-018893b469c3.png)

_Figure 1 – MVC Architecture_

Almost all the logic is contained in the processes, which thus forms the centre of the entire system architecture and connects or Objects with the GUI seen and accesd by the user.

## Component Diagram

![](RackMultipart20221109-1-w1gm7l_html_d3fdad1c6dce7d39.png) 
![image](https://user-images.githubusercontent.com/96117483/200803072-0ece43b9-e94e-4856-9001-7b4c704e09ca.png)


_Figure 2 - Logic of the plugin_

In the figure above, you can see the new architecture design that depicts the structure of the application (cf. Figure 2). As you can see in the illustration, the user only interacts with the graphical user interface in this case the different views. The Input is then validated and prosseced by the processes. The different processes then do the work to put the input in our different Objects. These then will again be mapped by the processes on the Views.

# System design

The program is designed as a stand-alone application with input from the Modelling wizard. The "Program" class receives information from the Modelling wizard plugin and sends it to the GUI which displays the information for the user to interact with.

## Views
The views are our whole GUI and is based on the Newest WPF format WinUI3. Therfore the views is based on different XML pages. In this system we are loading the App.xml page first, this page is only a dummy page to swap to the MainWindow.xml. With this aproatch we could easely load a different MainWindow without the need to also load a whole page with all its objects.
### Main Window
In the MainWindow.xml we display almost no data. Its main use is to hold the controll elements and some basic overview. With the control elements you can ether for example Open a file, create a New one or navigate to one of our different sub pages.
### Sub Pages
These Pages are the place where the current loaded data from Instances is displayed and can be eddited by the user.
## Processes
All the Processes are different Static C# classes. These classes hold different methods and would be caled librarys in a more procedural aproatch.
### General Functions
In general Functions ar all our classes with Functions witch serve no higher purpose, like SeartchForGUID.cs. This file holds the seartch for GUI method, its parameter is a string the GUID and the Return value is a Library with this GUID or NULL if no Library is found. Its a recursive seartch for a GUID of a Library its Main use is to find the Library witch is currently selectet, to view its Attrebutes.
### Library
The Library folder currently only holds everything to Load the librarys. For a good overview we decided to make two different Load files. The main Load.cs has a different functions these are manly used to Load all the nessesary data from a byte array it returns all the RollClasses, Interfaces and SystemUnitClasses of the byte array. To achieve this we first of all use the AML.Engin to try and load a CAEXDocument object from the array and then recursifly load all sub Libraries and all Attrebutes with sub attrebutes. The LoadStandardLibrary.cs only hoalds a method to load all the preloaded files witch hoald the basic classes we use to add newLibrarys to our file.
### New
In this folder all the clases are stored we use to create a new document. As the only required Library is the SystemUnitClass we only have the CreateSysClass.cs class. The only used function is a void function called execute witch takes no parameters, it generates a new emty SystemUnitClass in our instances.
### Open 
The Open.cs class has the open method witch takes in and returns the same objects as the load file. It is only also used to load .xaml files, it uses the load method of Load.cs to open .aml files. The loaded classes are stored in the different Instances.
### Save
Tis function Should use our instances objects to save them ether into the old CAEXDocument object or create a new one. Due to time Limetations this function is currently not implementet.
## Objects



| **Classname** | _ **S** __**torage**__ **location** _ |
| --- | --- |
| About | [https://github.com/robinziegler/TINF21C\_Team4\_Modelling\_Wizard\_Improvements/tree/master/SOURCE/Plugin/About.xaml.cs](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/tree/master/SOURCE/Plugin/About.xaml.cs) |
| AnimationClass | [https://github.com/robinziegler/TINF21C\_Team4\_Modelling\_Wizard\_Improvements/tree/master/SOURCE/Plugin/AnimationClass.cs](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/tree/master/SOURCE/Plugin/AnimationClass.cs) |
| AutomationMLDataTables | [https://github.com/robinziegler/TINF21C\_Team4\_Modelling\_Wizard\_Improvements/tree/master/SOURCE/Plugin/AutomationMLDataTables.cs](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/tree/master/SOURCE/Plugin/AutomationMLDataTables.cs) |
| ClassOfListFromReferenceFile | [https://github.com/robinziegler/TINF21C\_Team4\_Modelling\_Wizard\_Improvements/tree/master/SOURCE/Plugin/ClassOfListsFromReferencefile.cs](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/tree/master/SOURCE/Plugin/ClassOfListsFromReferencefile.cs) |
| DeviceDescription | GUI: [https://github.com/robinziegler/TINF21C\_Team4\_Modelling\_Wizard\_Improvements/tree/master/SOURCE/Plugin/DeviceDescription.Designer.cs](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/tree/master/SOURCE/Plugin/DeviceDescription.Designer.cs)_Logic:_ [https://github.com/robinziegler/TINF21C\_Team4\_Modelling\_Wizard\_Improvements/tree/master/SOURCE/Plugin/DeviceDescription.cs](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/tree/master/SOURCE/Plugin/DeviceDescription.cs) |
| ModellingWizard | [https://github.com/robinziegler/TINF21C\_Team4\_Modelling\_Wizard\_Improvements/tree/master/SOURCE/Plugin/ModellingWizard.xaml.cs](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/tree/master/SOURCE/Plugin/ModellingWizard.xaml.cs) |
| MWController | [https://github.com/robinziegler/TINF21C\_Team4\_Modelling\_Wizard\_Improvements/tree/master/SOURCE/Plugin/MWController.cs](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/tree/master/SOURCE/Plugin/MWController.cs) |
| MWData | [https://github.com/robinziegler/TINF21C\_Team4\_Modelling\_Wizard\_Improvements/tree/master/SOURCE/Plugin/MWData.cs](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/tree/master/SOURCE/Plugin/MWData.cs) |
| MWDevice | [https://github.com/robinziegler/TINF21C\_Team4\_Modelling\_Wizard\_Improvements/tree/master/SOURCE/Plugin/MWDevice.cs](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/tree/master/SOURCE/Plugin/MWDevice.cs) |
| Resources | [https://github.com/robinziegler/TINF21C\_Team4\_Modelling\_Wizard\_Improvements/tree/master/SOURCE/Plugin/Resources](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/tree/master/SOURCE/Plugin/Resources) |
| SearchAMLComponentFile | [https://github.com/robinziegler/TINF21C\_Team4\_Modelling\_Wizard\_Improvements/tree/master/SOURCE/Plugin/SearchAMLComponentFile.cs](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/tree/master/SOURCE/Plugin/SearchAMLComponentFile.cs) |
| SearchAMLLibraryFile | [https://github.com/robinziegler/TINF21C\_Team4\_Modelling\_Wizard\_Improvements/tree/master/SOURCE/Plugin/SearchAMLLibraryFile.cs](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/tree/master/SOURCE/Plugin/SearchAMLLibraryFile.cs) |

# Subsystem specification

All modules have no external data.

## \<MOD.001\>: Graphical User Interface (GUI)

| _ **\<MOD.001\>** _ | _Graphical User Interface_ |
| --- | --- |
| _ **System requirements covered:** _ | _/LF10/, /LF30/, /LF40/, /LF50/, /LF60/, /LF70/, /LF80/, /LD20/_ |
| _ **Service:** _ | _The graphical user interface is taking input from the user and sending it to the controller by calling event functions._ |
| _ **Interfaces:** _ | _-__--_ |
| _ **Storage location:** _ | [https://github.com/robinziegler/TINF21C\_Team4\_Modelling\_Wizard\_Improvements/tree/master/SOURCE/Plugin/DeviceDescription.Designer.cs](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/tree/master/SOURCE/Plugin/DeviceDescription.Designer.cs) |
| _ **Modul documentation:** _ | [https://github.com/H4CK3R-01/TINF20C\_ModellingWizard\_Devices/wiki/MOD.001:-Graphical-User-Interface-(GUI)](https://github.com/H4CK3R-01/TINF20C_ModellingWizard_Devices/wiki/MOD.001:-Graphical-User-Interface-(GUI)) |

## \<MOD.002\>: Controller

| _ **\<MOD.002\>** _ | _Controller_ |
| --- | --- |
| _ **System requirements covered:** _ | _/LF10/, /LF20/, /LF30/, /LF60/, /LF70/, /LF80/, /LD10/, /LD20/_ |
| _ **Service:** _ | _Logic distribution is handled by the controller. It is reacting to the events triggered by the GUI and takes care of creating the respective objects. Also the input and output functions are implemented in the controller._ |
| _ **Interfaces:** _ | _Interface of AMLX packages. For export/import of amlx files there is the MWData class._ |
| _ **Storage location:** _ | [https://github.com/robinziegler/TINF21C\_Team4\_Modelling\_Wizard\_Improvements/tree/master/SOURCE/Plugin/DeviceDescription.cs](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/tree/master/SOURCE/Plugin/DeviceDescription.cs) |
| _ **Modul documentation:** _ | [https://github.com/H4CK3R-01/TINF20C\_ModellingWizard\_Devices/wiki/MOD.002:-Controller](https://github.com/H4CK3R-01/TINF20C_ModellingWizard_Devices/wiki/MOD.002:-Controller) |

## \<MOD.003\>: Runtime

| _ **\<MOD.003\>:** _ | _R__untime_ |
| --- | --- |
| _ **System requirements covered:** _ | _/LF40/_ |
| _ **Service:** _ | _This part of the programme turns the plug-in into a standalone application. The goal is that it has the same feature set as the AutomationML editor on which the plugin runs._ |
| _ **Interfaces:** _ | _---_ |
| _ **Storage location:** _ | [https://github.com/robinziegler/TINF21C\_Team4\_Modelling\_Wizard\_Improvements/tree/master/SOURCE/Application/Program.cs](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/tree/master/SOURCE/Application/Program.cs) |
| _ **Module documentation** _ | [https://github.com/H4CK3R-01/TINF20C\_ModellingWizard\_Devices/wiki/MOD.003:-Runtime](https://github.com/H4CK3R-01/TINF20C_ModellingWizard_Devices/wiki/MOD.003:-Runtime) |

# Technical Concepts

## Persistence

The Usage of the publicly available "AMLX" package standard allows the system to be persistent. It also makes the created or edited models available via the AutomationML Editor. Having a persistent application is best used for an industrial environment.

## Communication with other IT-Systems

The plugin already had the problem that it was dependent on external programmes. Thus, "IODD" and "GSD" programme types had to be converted in order to be able to use them. currently the conversion is somewhat implemented and or goal is to fix the occurring bugs. The advantage of this is that the user does not have to install external dependencies which might cause even more uncontrollable errors. This means that, in the best case, the only cause of action from the user to load "IODD" and "GSD" file types is by using the Windows file system.

## Deployment

To develop the application, one has to install a valid version of Visual Studio, the most recent version is "Visual Studio 2022". As for it now to use the application it can be installed via a installer, we might have to change the application into a single executable.

## Data validation

All data checks are running in the background, invisible for the user. The controller is checking for missing information and incorrect entries, that must be specified as mandatory information for examplebefore a conversion can take place, the input file (GSM, IODD and CSP+) needs to be vali-dated to ensure a conversion is possible. The data validation currently checks for the wrong entries while loading a file. It should be able to at least load a file without every mandatory entry, but not save it.

## Exception handling

_Exception handling is necessary to prevent errors caused by the user while using the program. So called "try-catch" blocks are used to 'catch' these and prevent unwanted or incorrect behavior of the software. This way, the user is informed about what did not work and he/she may be able to fix the problem. For user compatibility if point 7.4 throws an exeption while saving the user should be shown the exact location where the error is in the GUI._

# Figures

[Figure 1 – MVC Architecture](#_Toc102130525)

[Figure 2 - Logic of the plugin](#_Toc102130526)

[Figure 3 - Programme Concept](#_Toc102130527)

[Figure 4 - Class design from the main application](#_Toc102130528)

[Figure 5 - Class design from the Modelling Wizard](#_Toc102130529)

[Figure 6 - MVC pattern](#_Toc102130529)

#