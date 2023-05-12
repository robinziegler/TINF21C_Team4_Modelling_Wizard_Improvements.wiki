# Change History

|Version|Date|Author|Comment|
| -- | -- | -- | -- |
|0.1|07.10.2022|**[Dana Frey](https://github.com/DanaFrey)**|created|
|0.2|14.10.2022|**[Dana Frey](https://github.com/DanaFrey)**|Added ‘Introduction’ and ‘Use Cases’|
|0.3|17.10.2022|**[Dana Frey](https://github.com/DanaFrey)**|Added 'Features'|
|0.4|19.10.2022|**[Dana Frey](https://github.com/DanaFrey)**|reworks|
|0.5|20.10.2022|**[Dana Frey](https://github.com/DanaFrey)**|Added 'Enhancements' and did reworks|
|0.6|10.05.2023|**[Dana Frey](https://github.com/DanaFrey)**|Updates for each chapter|
|1.0|12.05.2023|**[Dana Frey](https://github.com/DanaFrey)**|Updates for the final version|

# 1. Introduction

Our project deals with the already existing program called „Modelling Wizard“. The program can create a device model in a graphical user interface (GUI). It is possible to add device interfaces (such as physical ports) or file attachments to the created device model. If the user already owns descriptive files, those files can be used to create a device model as well. The current version of the Modelling Wizard is capable of handling AMLX, AML, EDZ, IODD and GSD imports.
The goal of our project is to create a more user-friendly version of the Modelling Wizard which includes an improved version of the GUI as well as fixing bugs and refactoring the code by the team beforehand.

## 1.1 Product Environment

AutomationML (AML) is the short form of Automation MarkUp Language and is used to describe parts of automation plants as objects. These objects can consist of multiple other objects and can be part of a larger assembly of objects. That way AML can be used to describe a single screw or an entire robot with the necessary level of detail. AML makes use of various standards to describe the following plant components:

1.	CAEX (Computer Aided Engineering Exchange) to describe attributes of objects and their relations in a hierarchical structure. This is called a system topology. In this respect, CAEX forms the overarching integration framework of AutomationML.
2.	COLLADA to describe the geometry and 3D Models of an object
3.	COLLADA also integrates motion planning. It describes the connections and relations of moveable objects, which is called Kinematics.
4.	PLCopen XML describes the logic. Internal behavior and states if objects, action-sequences and I/O connections are implemented via this format. An IODD (IO Device Description) file describes the sensor and actuator of a plant or component. It also contains information on identify, parameters, process data, communication and more. It is written in XML-format, same as AML, which ensures a conversion.




# 2. Use Cases

Our project doesn't include new added Use Cases and focuses more on the improvement of the given project. Therefore, the following Use Cases have been taken over by the previous team to still be able to visualize the current program’s Use Cases.

## 2.1 <UC.001> Create new device
|Use Case's Objective:|User wants to create a device|
| -- | -- |
|System Boundary:|The application itself|
|Precondition:|The user needs to have the minimal required data for the device on hand. The program needs to be installed on the user’s system and opened.|
|Postcondition on success:|The entered data is displayed completely and correctly|
|Involved Users:|Every end-user of the application|
|Triggering Event:|When the user opens the application and uses the 'New' function to create a new device|

![UC1 drawio](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/assets/96415701/8f8c9257-20cf-48e8-b30b-69af342e74f6)


## 2.2 <UC.002> Save device

|Use Case's Objective:|User wants to save a device by using the ‘Save’ function|
| -- | -- |
|System Boundary:|The application itself|
|Precondition:|The user created a device|
|Postcondition on success:|The user created or loaded at least one device successfully|
|Involved Users:|Every end-user of the application|
|Triggering Event:|When the user has an opened device which the user wants to save|

![UC2 drawio (1)](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/assets/96415701/bd4e3a3f-fe40-49b0-91a2-d72a91ed9ff9)


## 2.3 <UC.003> Create interface from existing library

|Use Case's Objective:|User wants to create a device interface by adding an interface from one of the existing libraries
| -- | -- |
|System Boundary:|The application itself|
|Precondition:|The user needs to have the minimal required data for the device or interface to be added.|
|Postcondition on success:|The user has successfully added an interface to his device|
|Involved Users:|Every end-user of the application|
|Triggering Event:|When the user wants to add a device interface|

![UC3 drawio](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/assets/96415701/77ea3770-8e40-489f-afb6-cf3f69909d7c)


## 2.4 <UC.004> View device data 

|Use Case's Objective:|After at least one device was successfully created, the device data should be visible and editable on the user interface|
| -- | -- |
|System Boundary:|The application itself|
|Precondition:|The user created or loaded a device|
|Postcondition on success:|The user created or loaded at least one device successfully and its data is visible on the screen|
|Involved Users:|Every end-user of the application|
|Triggering Event:|When the user wants to view device data|

![UC4 drawio](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/assets/96415701/745557af-7c13-450d-b52c-a05eec0c7db4)



## 2.5 <UC.005> Add attachments to device

|Use Case's Objective:|It is possible to add an attachment to the object, such as a manufacturer's icon|
| -- | -- |
|System Boundary:|The application itself|
|Precondition:|The user created or loaded a device|
|Postcondition on success:|The user has successfully added an attachment to his device|
|Involved Users:|Every end-user of the application|
|Triggering Event:|When the user has the need to edit device data and add attachments such as icons.|

![UC5 drawio](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/assets/96415701/8b45f261-fba0-4ae2-a7ab-ddd03f51ba40)


## 2.6 <UC.006> Add system unit classes to device

|Use Case's Objective:|User wants to add a system unit class to existing device|
| -- | -- |
|System Boundary:|The application itself|
|Precondition:|The user created or loaded a device|
|Postcondition on success:|The user has successfully added a system unit class to his device|
|Involved Users:|Every end-user of the application|
|Triggering Event:|When the user has the need to add a system unit class to his device|

![UC6 drawio](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/assets/96415701/4d89f067-fd94-4407-855a-3f59a70e145d)


## 2.7 <UC.007> Add role class to device

|Use Case's Objective:|User wants to add a role class to existing device|
| -- | -- |
|System Boundary:|The application itself|
|Precondition:|The user created or loaded a device|
|Postcondition on success:|The user has successfully added a role class to his device|
|Involved Users:|Every end-user of the application|
|Triggering Event:|When the user has the need to add a role class to his device|

![UC7 drawio](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/assets/96415701/37c861f3-53e1-4897-a52b-4045dfd6437e)


## 2.8 <UC.008> Add individual library

|Use Case's Objective:|User wants to add an individual library to application|
| -- | -- |
|System Boundary:|The application itself|
|Precondition:|The user created or loaded a device|
|Postcondition on success:|The user has successfully added an individual library  to application|
|Involved Users:|Every end-user of the application|
|Triggering Event:|When the user has the need to add an own library|

![UC8 drawio](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/assets/96415701/729ead01-9e45-452d-809c-eac25c14aed6)



# 3. Functional Features


## 3.1.1 /LF11/ Import

The application should be able to import a file by the absolute path to the file. This import supports files of the file types AMLX, AML, EDZ, IODD and GSD.

## 3.1.2 /LF12/ File validation

The system shall be able to detect wrongly formatted imported files and throw an error to the user.

## 3.1.3 /LF13/ Error handling

The system shall be able to handle errors (unexpected shut down, wrongly formatted files, ...) and throw an error to the user. If an error appears to be in a specific part of the program, the cursor should be pointed to that exact location. 

## 3.1.4 /LF14/ Edit device

When the attributes of a loaded device are displayed to the user, the user should be able to edit every attribute he wants to change.

## 3.1.5 /LF15/ Create device

When the application is started, the user should be able to create a new and empty device model.

## 3.1.6 /LF16/ Export device

When the user has edited a device, he should be able to save the device to a file.

## 3.1.7 /LF17/ Easy Mode

When the user wants to hide additional attribute information -visible in the "System Classes"-Tab-, he can press the 'Easy Mode'-button. 'Easy mode' is the default mode.

## 3.1.8 /LF18/ Expert Mode

When the user wants to display additional attribute information -which was not visible in the "System Classes"-Tab before-, he can press the 'Expert Mode'-button.


# 4. Non functional Features

## 4.1.1 /NF11/ GUI

The system should display a graphical user interface after startup of the standalone application. The user will interact with this GUI for every other functionality of the application. The first prototype includes the changes in the existing UI and is shown in the [Usability Concept](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/wiki/New-Usability-Concept). The final prototype is a complete redesign of the old interface.

**Old GUI from the previous Modelling Wizard team (in easy mode):**
![image](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/assets/96415701/335f61af-303b-414c-aa3f-b67212cee81e)

**Old GUI from the previous Modelling Wizard team (in "advanced" mode = expert mode):**
![image](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/assets/96415701/ee388c6d-c5ea-418e-9631-ed22edb0b592)

**Final GUI version (in easy mode):**
![image](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/assets/96415701/55d6560e-66b5-44cb-9f01-a1f7357d31e4)

**Final GUI version (in expert mode):**
![image](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/assets/96415701/6eb49083-359f-474c-8be9-26c54f8424a3)

The graphical user interface should be user friendly. There should not be an overwhelming amount of information, button areas should easily be clickable, there should be no unnecessary buttons, etc..

When a device is loaded or created the attributes of the element should be displayed directly and easily readable for the user.


## 4.1.2 /NF12/ Portable

The programm should be runnable without any installation.

## 4.1.3 /NF13/ Performance

The application should respond instantly after a user's action.

## 4.1.4 /NF14/ Compatibility

The application should be executable on every current system such as Windows 10 or higher. Furthermore the application is only executable on the Windows platform.


# 5. Bug fixes
[/BUG10/DataModels](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/issues/12)

[/BUG20/OpenSavedFiles](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/issues/5)

[/BUG30/DeleteWithoutConfirmation](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/issues/27)

[/BUG40/DeletedInterface](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/issues/28)

[/BUG50/ListViewForAttributes](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/issues/75)

[/BUG60/SeperateMenuBar](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/issues/72)

[/BUG70/VisualDisplacement](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/issues/71)

[/BUG80/TextColoursRemoved](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/issues/68)

[/BUG90/ThemeChangesDialog](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/issues/66)

[/BUG100/WrongColouring](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/issues/62)

[/BUG110/Semantic](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/issues/60)

[/BUG120/ContentDialogSize](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/issues/52)

[/BUG130/VisualFeedback](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/issues/134)

[/BUG140/CrashWhileEdit](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/issues/130)

[/BUG150/AttributeHighlight](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/issues/115)

[/BUG160/LibraryVisualization](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/issues/114)

[/BUG170/LocalStorage](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/issues/97)

[/BUG180/WrongText](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/issues/82)

[/BUG190/WindowRefactoring](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/issues/132)

[/BUG200/DialogCancel](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/issues/133)

[/BUG210/ChangeFilename](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/issues/135)

[/BUG220/DataGridSize](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/issues/136)

[/BUG230/UpdateStatus](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/issues/137)



# 6. Enhancements

The Enhancements describe different concept realizations our team implemented. By clicking on each link you will receive a more detailed description on what each enhancement stands for all provided with a dedicated purpose as well.

[/ENH10/DataModels](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/issues/13)

[/ENH20/DeviceName](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/issues/11)

[/ENH30/EasyMode](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/issues/10)

[/ENH40/ErrorHandling](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/issues/9)

[/ENH50/RemoveFileInputs](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/issues/8)

[/ENH60/SaveButtons](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/issues/7)

[/ENH70/OpenAndImport](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/issues/6)

[/ENH80/LoadLibraryRepositioning](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/issues/40)

[/ENH90/ModeIndicator](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/issues/41)

[/ENH100/RemoveAbout](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/issues/42)

[/ENH110/AttributesButton](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/issues/43)

[/ENH120/RemoveInterfaceClassLibrary](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/issues/44)

[/ENH130/RemoveColumn](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/issues/45)

[/ENH140/RemoveTableDisplay](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/issues/46)

[/ENH150/EditDataTypes](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/issues/47)

[/ENH160/DeleteOption](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/issues/48)

[/ENH170/RemoveTextfields](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/issues/49)

[/ENH180/InformationTexts](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/issues/50)

[/ENH190/Dialog](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/issues/51)

[/ENH200/AddingInterfaces](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/issues/53)

[/ENH210/AddTable](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/issues/54)

[/ENH220/AMLFiles](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/issues/57)

[/ENH230/Attachements](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/issues/58)

[/ENH240/DarkLightMode](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/issues/61)

[/ENH250/TitleBar](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/issues/63)

[/ENH260/UpdateTables](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/issues/64)

[/ENH270/ReplaceListView](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/issues/70)

[/ENH280/AboutDialog](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/issues/73)

[/ENH290/Filename](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/issues/76)

[/ENH300/UnsavedChanges](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/issues/77)

[/ENH310/ValueValidation](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/issues/78)

[/ENH320/StartDialog](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/issues/79)

[/ENH330/AddRoleClass](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/issues/85)

[/ENH340/VisualLoading](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/issues/88)

[/ENH350/SaveOptions](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/issues/89)

[/ENH360/AutomaticExpansion](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/issues/112)

[/ENH370/NavBarIcons](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/issues/113)

[/ENH380/BackArrow](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/issues/116)


# 7. References
* [SRS by Repository of TINF20C](https://github.com/H4CK3R-01/TINF20C_ModellingWizard_Devices/wiki/1.-Software-Requirements--Specification#UC3 )
* Software Engineering lessons by Markus Rentschler and Christian Holder

# 8. Glossary

|AML|Automation Markup Language is an open standard data format for storing and exchanging plant planning data|
| -- |     -- |
|AMLX|AML Package|
|CAEX|Computer-Aided Engineering Exchange|
|EDZ|EPLAN Electric P8 Data Archive Zipped File|
|GSD|General Station Description|
|GUI|Graphical User Interface|
|IODD|Input/Output Device Description|