**Change History**

**Version** | **Date** | **Author** | **Comment**
-- | -- | -- | --
0.1 | 28.04.2023 | Fabian Kreuzer| Created

# Scope

This module contains all the classes witch contain objects we use in our Programm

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

This module provides the Modells for the application. It hoalds everything we need to display, and also classes witch can help us adapt some standard C# .Net or WinUI3 objects into our programm.
# Analysis

The main use is the Instance Class. This Class hoalds the current state of the program like the enabled options or the currently loaded file Data. It also holds the datamodels used througout the program. these datamodels are used in the GUI and the Processes since the GUI displays the Data and the Processes process it. 

# Design

We desinged this as a library of classes witch eatch hold the coresponding objects.

Library hoalds everything what is needed to Get a RollClass with all subClasses, there subclasses so on so on. It also holds the atrebutes of these Classes. 

Attatchments this is an object used to store an atatchment into the instance it has an Name and its contend in base64

Instances in this we save the current state of the programm lke the currently Loaded Roll-/Interface- and SystemUnit-Classes we also save the standard librarys, all is saved as an Library object there. The Attatchments of the current instance are saved as an Attatchment Object.

# Implementation

# Module Tests
**Req.-ID** | **Test suite** | **Status** 
-- | -- | -- 
LF10| TS-002 | succes
LF20| TS-002, TS-003 | succes
LF30| TS-003 | succes
LF70| TS-001 | succes
LF80| TS-002 | fail