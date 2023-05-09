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

# Design

# Implementation

# Module Tests