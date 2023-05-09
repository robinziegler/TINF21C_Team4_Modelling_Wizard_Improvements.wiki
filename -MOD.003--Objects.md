**Change History**

**Version** | **Date** | **Author** | **Comment**
-- | -- | -- | --
0.1 | 28.04.2023 | Fabian Kreuzer| Created

# Scope

This module shows the processes in a more detailed way. It shows how the Project is working in the backend and how the input from the user is validated and processed.

# Glossary

The Modelling Wizard for Devices is a standalone software that can be used to create or modify devices and interfaces. It can also be used to import CAEX 2.15 and CAEX 3.0 files that will be converted to the AMLX (.aml; .amlx; .xml;) package.

# Module Requirements

## Requirements

* LF10: Import 
* LF20: File validation
* LF30: Error handling
* LF70: Create device
* LF80: Export device

## Module Context

This module provides the backend of the application. It is responsible for ensuring that the data in the graphical user interface is all correct and also that all the required data is in place. The data entered is then processed by the controller and put into the correct structure. If any information for creating an AMLX file is missing, the user will be informed about it via a specific error message. Images are attached as an external file in the AMLX container. Interfaces, role class and all associated libraries are stored in the root-aml file. Afterwards the file can be exported. The controller is also responsible for allowing the import of AMLX files. If this is not possible the user will be informed.
# Analysis

The main task of the Processes is to open old files, create new ones and to load the standard librarys. When changing your options the processes may load the given option into Instances so that the GUI knows what it has to display. It also holds the methods to seartch for GUID of a LoadedLibrary in Instances. The save function might not implementet due to time restriktions. While Opening the files it has to be considerd that not all given files have a correct format or are curupted, if one is the case it should be given the user as an feedback. We also should implement the option to not only load .aml and .amlx files but also .edz files. for this use the converter class from the old project should be used. When creating New files we should give the user a SystemUnitClass as a base node. 

# Design

We desinged this as a library of Static classes witch eatch hold the coresponding functions.

Load hoalds everything what is needed to get all Rolclasses, InterfaceClasses and SystemUnitClasses out of anny .aml or .amlx file. This class has only one public function witch should return thre different Library objects. All the other private functions are oly used to enshure everything is loaded. it has a byte array as an input.

Open open is used when the user clicks on Open, it checks the file endings and then  makes a byte array of the contents these are send to Load and after that are stored in Instances as LoadedLibrarys.

New is used when teh user creates a New file it asks the user if her whants to discard unsafed changes if he has anny and after that we flush the LoadedLibrarys and create a new SystemUnitClass as a base.

# Implementation

# Module Tests
**Req.-ID** | **Test suite** | **Status** 
-- | -- | -- 
LF10| TS-002 | succes
LF20| TS-002, TS-003 | succes
LF30| TS-003 | succes
LF70| TS-001 | succes
LF80| TS-002 | fail