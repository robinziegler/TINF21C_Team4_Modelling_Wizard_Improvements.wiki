![Aspose Words 7400f07a-0e78-4b61-b22c-e392b0b058fc 001](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/assets/96349960/144dfc30-9940-44a0-83c5-02ada91c5b24)







**User Manual**

(TINF21C, SWE) 











**Project:**	Modelling Wizard Improvements 



**Customer:**	Markus Rentschler 

Christian Holder 



**Team:**		Project Manager 	– Robin Ziegler (<inf21100@lehre.dhbw-stuttgart.de>) 

Developer 		– Nils Hoffmann (<inf21194@lehre.dhbw-stuttgart.de>) 

Test Manager 		– Michael Grote (<inf21111@lehre.dhbw-stuttgart.de>) 

System Architect 	– Fabian Kreuzer (<inf21106@lehre.dhbw-stuttgart.de>) 

Tech. Documentation	– Dana Frey (<inf21099@lehre.dhbw-stuttgart.de>) 

Product Manager	– Maximilian Trumpp (<inf21123@lehre.dhbw-stuttgart.de>) 

Graphical Designer	– Sophie Kirschner (<inf21083@lehre.dhbw-stuttgart.de>)





**Change History** 

|**Version** |**Date** |**Author** |**Comment** |
| :- | :- | :- | :- |
|0\.1 |10.05.2023|Nils Hoffmann|created|
|0\.2|11\.05.2023|Nils Hoffmann|Revision|



















# Table of Contents
[1.	Introduction](#_toc134664980)

[1.1 Overview](#_toc134664981)

[1.2 Glossary](#_toc134664982)

[2.	Installation](#_toc134664983)

[3.	Starting screen](#_toc134664984)

[4.	Graphical User Interface](#_toc134664985)

[4.1 General Information](#_toc134664986)

[4.1.1	Selecting and adding a Library ](#_toc134664987)

[4.1.2	System Classes tab](#_toc134664988)

[4.1.3 Interfaces tab](#_toc134664989)

[4.1.4 Attachments tab](#_toc134664990)

[4.2	File Import](#_toc134664991)

[4.3	File Export](#_toc134664992)

[4.4	Change editing mode](#_toc134664993)

[4.5	Dark- and Lightmode](#_toc134664994)

[4.6	Change CAEX Version](#_toc134664995)

[5.	Copyright](#_toc134664996)


#


Note

Since most of the functionality has not been changed in comparison to the old version the user manual has similarities of some sorts. The main changes are a rework of the usability, the design and the overall functionality.



1. # <a name="_toc134664980"></a>Introduction

## <a name="_toc134664981"></a>1.1 Overview

The purpose of the user manual is to explain how to use the Modeling Wizard program. It is written in such a way that even novice users can understand how to use the standalone app. It includes instructions for installing the program, using the general interface, and importing and exporting files.

## <a name="_toc134664982"></a>1.2 Glossary

**AML** Automation mark-up language is an open standard data format for storing and exchanging plant planning data.

**AML Editor** Abbreviation for the AutomationML-Editor

**AMLX** AML Package

**CAEX** Computer-Aided Engineering Exchange

**C#** High level language often used for programming

**GSD** General-Station-Description

**GUI** Graphical User Interface

**IODD** Input/Output Device Description

**.NET** The .NET Framework is a software development and runtime environment developed by Microsoft for Microsoft Windows.

**ZIP** archive file format

1. # <a name="_toc134664983"></a>Installation

For the Installation process, please follow the guide located [here](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/wiki/Instruction)





1. # <a name="_toc134664984"></a>Starting screen
![Aspose Words 7400f07a-0e78-4b61-b22c-e392b0b058fc 002](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/assets/96349960/190b14d4-929d-44b3-ad36-8b1ec7eb38c3)



When you open the Modelling Wizard you should be confronted with this menu. 

If you want to use an existing file to work on, please click on “Open File”.
If you rather want to start from the beginning and create a new file, please click on “Create new File”. 

If you click on “Open File”, a new Window should open where you can select the file you want to work on.
If you click on “Create new File”, the standard Graphical User Interface will appear.


1. # <a name="_toc134664985"></a>Graphical User Interface
![Aspose Words 7400f07a-0e78-4b61-b22c-e392b0b058fc 003](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/assets/96349960/102a5e1b-052f-40f5-8b9c-6d3b31bb3da9)

## <a name="_toc134664986"></a>4.1 General Information

The purpose of this chapter is to explain the user interface for Modelling Wizard. There are four tabs in the program that contain information. The functions of each tab and their options will be explained in its own subsection.	

### 4\.1.1 Selecting and adding a Library 
There is a button labeled "Libraries" in the header bar. Libraries serve as templates for adding individual classes. You can select one of the already loaded libraries or add a new one. To add a library, press the "Add Library" button. Now the file explorer opens, and you can load the desired library.

![Aspose Words 7400f07a-0e78-4b61-b22c-e392b0b058fc 004](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/assets/96349960/0e2e4514-f249-47f7-86d3-c5800cc5a9c2)


### <a name="_toc134664987"></a>4.1.2 System Classes tab
This tab allows to view and edit the System Classes of the device. 

On the left side there is a navigation view with the loaded System Unit Classes. For a new file, only the "AutomationComponent" class is displayed. Now you can select the desired class. After the selection, the attributes are displayed on the right side. If the object contains single components of attributes, they will be displayed collapsed. You can now expand the individual elements by clicking on the small arrow in front of the desired component name. 

The individual attributes are displayed in a table and can now be edited. To do this, double-click on the value column of the desired attribute. Please note that Manufactorer and ProductCode are required data. These are therefore also highlighted in color. If one of these values is not filled in, the row will be highlighted in red. After a valid input, the color will change to green. 

It is possible to add a new System Unit Class by pressing the Add button located at the bottom left. A dialog window will open. In the dialog window the currently available System Unit Classes are displayed, which are loaded from the used library. Now you can select an element or class from the displayed list. If you want to add only a single object, you have to open the top class of the desired object by clicking on the small arrow in front of the class name. If a class does not have this arrow, there are no other child objects of the class.

Also, it is possible to remove added system classes. To do this, move the mouse to the left navigation bar and right-click on the System Unit Class to be removed. Now a dialog window opens. Here you must confirm that you want to remove the desired class. If you do not want to remove the selected class, cancel the process with the "Cancel" button.

### <a name="_toc134664988"></a>4.1.3 Role Classes tab
This tab allows to view and edit the Role Classes of the device. 

On the left side there is a navigation view with the loaded Role Classes. For a new file, no class is displayed. It is possible to add a new System Unit Class by pressing the Add button located at the bottom left. A dialog window will open. In the dialog window the currently available System Unit Classes are displayed, which are loaded from the used library. Now you can select an element or class from the displayed list. If you want to add only a single object, you have to open the top class of the desired object by clicking on the small arrow in front of the class name. If a class does not have this arrow, there are no other child objects of the class.

Now you can select the desired class. After the selection, the attributes are displayed on the right side. If the object contains single components of attributes, they will be displayed collapsed. You can now expand the individual elements by clicking on the small arrow in front of the desired component name. 

The individual attributes are displayed in a table and can now be edited. To do this, double-click on the value column of the desired attribute. Please note that Manufacturer and Productcode are required data. These are therefore also highlighted in color. If one of these values is not filled in, the row will be highlighted in red. After a valid input, the color will change to green. 

Also, it is possible to remove added role classes. To do this, move the mouse to the left navigation bar and right-click on the System Unit Class to be removed. Now a dialog window opens. Here you must confirm that you want to remove the desired class. If you do not want to remove the selected class, cancel the process with the "Cancel" button.

### <a name="_toc134664989"></a>4.1.4 Interfaces tab
The Interface tab allows you to add Interfaces to the device. On the left side there is a navigation view with the loaded Interfaces. For a new file, no interface is displayed. It is possible to add a new Interface by pressing the Add button located at the bottom left. A dialog window will open. In the dialog window the currently available interfaces are displayed, which are loaded from the used library. Now you can select an element or class from the displayed list. If you want to add only a single object, you have to open the top class of the desired object by clicking on the small arrow in front of the class name. If a class does not have this arrow, there are no other child objects of the class.

Also, it is possible to remove added interfaces. To do this, move the mouse to the left navigation bar and right-click on the interface to be removed. Now a dialog window opens. Here you must confirm that you want to remove the desired interface. If you do not want to remove the selected interface, cancel the process with the "Cancel" button.


![Aspose Words 7400f07a-0e78-4b61-b22c-e392b0b058fc 005](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/assets/96349960/62894836-7735-4acc-8d97-3c0fde6decd4)

### <a name="_toc134664990"></a>4.1.4 Attachments tab
The Attachments tab offers the possibility to add attachments like pictures or PDFs to your device file. To do as such, simply click “Add attachments” and a file browser opens where you can select your file to attach. For supported file formats (currently only txt files) the content is displayed on the right side.

Also, it is possible to remove added attachments. To do this, move the mouse to the left navigation bar and right-click on the attachment to be removed. Now a dialog window opens. Here you must confirm that you want to remove the desired attachment. If you do not want to remove the selected attachment, cancel the process with the "Cancel" button.

![Aspose Words 7400f07a-0e78-4b61-b22c-e392b0b058fc 006](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/assets/96349960/d89d4658-f950-4ae5-b8f6-cdaefb91ea5f)

2. ## <a name="_toc134664991"></a>File Import

Like previously mentioned, the Modeling Wizard program offers the capacity to import a file and show its properties. Kindly note that you are simply ready to open files that are saved in the AML (.aml; .amlx; .edz;) document type. To open an AML document, start the Modelling Wizard and select in the header bar "File" - > "Open". A file browser will open, where you can select the file.

![Aspose Words 7400f07a-0e78-4b61-b22c-e392b0b058fc 007](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/assets/96349960/58369eeb-bb25-4914-b732-1ae0a562c7d2)

2. ## <a name="_toc134664992"></a>File Export

To Export your data, select on the header bar “File” -> “Save”. A file browser will open, where you can choose a name and a location for the exported file. The default name will be the manufacturer and the product code of the first AutomationComponent in System Classes separated by a dot. 

![Aspose Words 7400f07a-0e78-4b61-b22c-e392b0b058fc 008](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/assets/96349960/7e1a70f5-5702-4410-8443-a36219305ae6)

2. ## <a name="_toc134664993"></a>Change editing mode

In order to improve the usability and user friendliness the application was split into two separate modes. The "Easy" mode and the "Expert" mode. To switch between the modes, click the "option" button in the header bar. There you see the option "Expert mode" if you are in easy mode and "Easy mode" if you are in expert mode.

![Aspose Words 7400f07a-0e78-4b61-b22c-e392b0b058fc 009](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/assets/96349960/2367bcdd-2146-4f0d-9a59-42107aa5cf61)

When you are in expert mode, the attribute list in the right-center of the screen contains more information than in easy mode.

![Aspose Words 7400f07a-0e78-4b61-b22c-e392b0b058fc 010](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/assets/96349960/7d9d0740-1ed7-4b67-8245-54924736ae27)

2. ## <a name="_toc134664994"></a>Dark- and Lightmode

To switch between dark- and lightmode, click the “Options” tab in the header bar and click on the Mode to switch to it. By the first run of the application the selected system theme from windows will be used.

![Aspose Words 7400f07a-0e78-4b61-b22c-e392b0b058fc 011](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/assets/96349960/9928f078-acfd-4afd-908d-63f88d70b5e2)

2. ## <a name="_toc134664995"></a>Change CAEX Version

To switch the current CAEX version you can select it in the "Options" which you can find in the toolbar menu.

![Aspose Words 7400f07a-0e78-4b61-b22c-e392b0b058fc 012](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/assets/96349960/bda7cb91-e19e-4e72-9d72-900c39f2ef7e)

The different versions are CAEX 3.0 and 2.15. If you are currently in CAEX 3.0 then you have the possibility to switch to 2.15 displayed in "Options" and vice versa.



1. # <a name="_toc134664996"></a>Copyright

The Modelling Wizard for Devices is a program that can be used to create or modify devices and interfaces. It can also be used to import IODD and GSDML, CAEX 2.15 and CAEX 3.0 files that will be converted to the AMLX (.aml; .amlx; .xml;) package.

Version 3.0.0

Design and Software development by

TINF17C DHBW Stuttgart

and Master Student Raj Kumar Pulaparthi, Otto-von-Guericke University Magdeburg

and TINF19C DHBW Stuttgart

and TINF20C DHBW Stuttgart 

and TINF21C DHBW Stuttgart 		This programm was created as a group project in the "Software Engineering" class.

TERMS AND CONDITIONS FOR COPYING, DISTRIBUTION AND MODIFICATION

The General Public License (GNU)

Copyright © 2023 TINF21C DHBW Stuttgart

This program is free software: you can redistribute it and/or modify it under the terms of the GNU General Public License as published by the Free Software Foundation, either version 3 of the License, or (at your option) any later version.

This program is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the GNU General Public License for more details.

You should have received a copy of the GNU General Public License along with this program. If not, see https://www.gnu.org/licenses/.

© TINF21C DHBW Stuttgart 2023

This program uses third-party software for the conversions of IODD and GSDML. All rights are reserved by the corresponding copyright owner.


