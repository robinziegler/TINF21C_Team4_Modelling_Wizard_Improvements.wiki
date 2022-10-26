# Table of contents


# Changelog
|Version|Date|Author|Comment|
|--|--|--|--|
|V0.1|15.10.2022|[Maximilian Trumpp](https://github.com/maximiliantrumpp)|Created first version|
|V0.2|18.10.2022|[Maximilian Trumpp](https://github.com/maximiliantrumpp)|Edit|
|V0.3|21.10.2022|[Maximilian Trumpp](https://github.com/maximiliantrumpp)||


# 1. Goal
The Goal is to revise the whole application. The focus should be on the revision of the UI and on the improve of the usability of the application. To improve the usability of the app, more parts of the easy mode should be moved to the advanced mode. Future more some functions, which are available over two menu points, with different options, should be bundled into one menu point. The normal user just wants to create or import an existing device and change single values and not wants to create a complex device. For a better usability its necessary to refractor the hole code, with the refactoring of the code the existing bugs needs to be fixed. In the case of an error the customers wished to be better informed and if possible, to directly jump with the cursor into the field, where the error was triggered.

# 2. Product Environment
AutomationML (AML) is the short form of Automation MarkUp Language and is used to describe parts of automation plants as objects. These objects can consist of multiple other objects and can be part of a larger assembly of objects. That way AML can be used to describe a single screw or an entire robot with the necessary level of detail. AML makes use of various standards to describe the following plant components:
1. CAEX (Computer Aided Engineering Exchange) to describe attributes of objects and their relations in a hierarchical structure. This is called a system topology. In this respect, CAEX forms the overarching integration framework of AutomationML.
2. COLLADA to describe the geometry and 3D Models of an object
3. COLLADA also integrates motion planning. It describes the connections and relations of
moveable objects, which is called Kinematics.
4. PLCopen XML describes the logic. Internal behavior and states if objects, action-sequences
and I/O connections are implemented via this format.
An IODD (IO Device Description) file describes the sensor and actuator of a plant or component. It also contains information on identify, parameters, process data, communication and more. It is written in XML-format, same as AML, which ensures a conversion.

# 3. Product Usage
## 3.1 Business Process
All Business Processes are included in the old [wiki](https://github.com/H4CK3R-01/TINF20C_ModellingWizard_Devices/blob/04980943011ff843bdf6ded0b3f02ac33294d35e/PROJECT/CRS/TINF20C_CRS_ModellingDevices_Team_1_0v1-2.pdf) of the application. Due to the requirement to fix the bugs and improve usability, now new business processes have emerged.

## 3.2 Use Cases
### 3.2.1 <UC.001> Create device in easy mode
|Use Caces Objective|User in easy mode wants to create a device by inserting the data manually into the user interface of the application|
|--|--|
|System Boundary|The application itself|
|Precondition|The user needs to know the minimal required parameters for the device. The program needs to be opened on the user's system.|
|Postcondition on success|The entered data is displayed completely and correctly. The user needs to easily find where to edit which parameter.|
|Contributed user|Every end-user of the application in easy mode.|
|Triggering event|When the user opens the application and uses the 'new device'.|

### 3.2.2 <UC.002> Create device in advanced mode
|Use Caces Objective|User in advanced mode wants to create a device by inserting the data manually into the user interface of the application and by manually adding device interfaces.|
|--|--|
|System Boundary|The application itself.|
|Precondition|The user needs to know the minimal required parameters for the device. If it’s a complex device, the user needs to know which interfaces are included. The program needs to be opened on the user’s system.|
|Postcondition on success|The entered data is displaced completely and correctly. The user needs to easily find where to edit which parameter or where to add or remove interfaces.|
|Contributed user|Every end-user of the application in advanced mode.|
|Triggering event|When the user opens the application and uses the ‘new device’ button.|

### 3.2.3 <UC.003> Edit device in easy mode
|Use Caces Objective|User in easy mode wants to edit a device by inserting the changed data manually into the user interface of the application.|
|--|--|
|System Boundary|The application itself.|
|Precondition|The program needs to be opened on the user’s system and the file needs to be opened.|
|Postcondition on success|The entered data is displayed completely and correctly. The user needs to easily find where to edit which parameter.|
|Contributed user|Every end-user of the application in easy mode.|
|Triggering event|When the user opens the application and opens a file by using the ‘open’ button in easy mode.|

### 3.2.4 <UC.004> Edit device in advanced mode
|Use Caces Objective|User in advanced mode wants to edit a device by inserting the changed data manually into the user interface of the application and by manually adding or removing interfaces.|
|--|--|
|System Boundary|The application itself.|
|Precondition|The user needs to know the minimal required parameters for the device. The program needs to be opened on the user’s system.|
|Postcondition on success|The entered data is displaced completely and correctly. The user needs to easily find where to edit which parameter or where to add or remove interfaces.|
|Contributed user|Every end-user of the application in advanced mode.|
|Triggering event|When the user opens the application and opens a file by using the ‘open’ button in advanced mode.|

### 3.2.5 <UC.005> Export device
|Use Caces Objective|The user wants to export a created or edited device.|
|--|--|
|System Boundary|The application itself.|
|Precondition|The user has created/added or loaded a device.|
|Postcondition on success|The entered data is displayed completely and correctly. The user has one device opened.|
|Contributed user|Every end-user of the application.|
|Triggering event|When the user uses the ‘export’ button.|

### 3.2.6 <UC.006> Format output as CAEX version 2.15/3.0
|Use Caces Objective|The user wants to save a created or edited device.|
|--|--|
|System Boundary|The application itself.|
|Precondition|The user has created/added or loaded a device.|
|Postcondition on success|The entered data is displayed completely and correctly. The user has one device opened.|
|Contributed user|Every end-user of the application in advanced mode.|
|Triggering event|When the user uses the ‘save' button.|

### 3.2.7 <UC.007> Load interfaces from library
|Use Caces Objective|The user wants to import an existing library.|
|--|--|
|System Boundary|The application itself.|
|Precondition|The user needs a correct library file. The program needs to be opened on the user’s system.|
|Postcondition on success|The entered library is displayed completely and correctly. All imported interfaces should be displayed.|
|Contributed user|The entered library is displayed completely and correctly. All imported interfaces should be displayed.|
|Triggering event|When the user opens the application and uses the ‘import interface’ button.|

### 3.2.8 <UC.008> Add attachment for the device
|Use Caces Objective|User wants to add an attachment to an opened device.|
|--|--|
|System Boundary|The application itself.|
|Precondition|The user needs an attachment. The program needs to be opened on the user’s system.|
|Postcondition on success|The attachment is attached to the device.|
|Contributed user|Every end-user of the application.|
|Triggering event|When the user opens the application and uses the ‘Add Attachment’ button to add an attachment.
              |

## 3.3 Features
In this chapter, the definable features are described and illustrated with figures.

### 3.3.1 /LF/Import
The application should be able to import a file by the absolute path to the file

### 3.3.2 /LF/FileValidation
The system shall be able to detect wrongly formatted imported files and throw an error to the user.

## 3.3.3 /LF30/ErrorHandling
The system shall be able to handle errors (unexpected shut down, wrongly formatted files, ...) and throw an error to the user.

## 3.3.4 /LF40/GUI

The system should display a graphical user interface after startup of the standalone application. The user will interact with this GUI for every other functionality of the application. For this, the application has to be converted from a plugin to a full application on its own.

## 3.3.5 /LF50/ Display device in a readable way
When a device is loaded or created the attributes of the element should be displayed directly and easily readable for the user.

## 3.3.6 /LF60/ Edit device
When the attributes of a loaded device are displayed to the user, the user should be able to edit every attribute he wants to change.

## 3.3.7 /LF70/ Create device
When the application is started, the user should be able to create a new and empty device model.

## 3.3.8 /LF80/ Export device
When the user has edited a device, he should be able to save the device to a file.

# 4.Product Data
## 4.1

# 5. Bug Fixes
[/BUG10/DataModels](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/issues/5)

[/BUG20/OpenSavedFile](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/issues/12)

# 6. Prototypes of the UI 
## 6.1 Prototype of the UI in easy mode
![Advanced Mode ](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/blob/master/PROJECT/CRS/EasyMode.jpg)
## 6.2 Prototype of the UI in advanced mode
![Advanced Mode ](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/blob/master/PROJECT/CRS/AdvancedMode.jpg)
# 7. Enhancements
[/ENH10/DataModels](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/issues/13)

[/ENH20/DeviceName](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/issues/11)

[/ENH30/EasyMode](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/issues/10)

[/ENH40/ErrorHandeling](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/issues/9)

[/ENH50/RemoveInputFields](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/issues/8)

[/ENH60/SaveButtons](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/issues/7)

[/ENH70/OpenAndImport](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/issues/6)

# 7. References
[1][GitHub Repository from TINF20C](https://github.com/H4CK3R-01/TINF20C_ModellingWizard_Devices)

# 8. Glossary
AML Automation Markup Language is an open standard data format for storing and exchanging plant planning data

AML DD AML Device Description

AMLX AML Package

CAEX Computer-Aided Engineering Exchange

CLI Command Line Interface

GUI Graphical User Interface

IODD Input/Output Device Description


