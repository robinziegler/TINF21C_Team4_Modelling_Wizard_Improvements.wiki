**Change History**

**Version** | **Date** | **Author** | **Comment**
-- | -- | -- | --
0.1 | 28.04.2023 | Fabian Kreuzer| Created

# Scope

The views are the GUI of this application everything the user can see or interact with happens here.

# Glossary

The Modelling Wizard for Devices is a standalone software that can be used to create or modify devices and interfaces. It can also be used to import CAEX 2.15 and CAEX 3.0 files that will be converted to the AMLX (.aml; .amlx; .xml;) package.

# Module Requirements

## Requirements

This Module provides the user interface therfore it for follows these requierments:

* LF40: GUI
* LF50: Display device in a readable way
* LF60: Edit device

## Module Context

This module provides a graphical interface. By adding interfaces, filling and editing the attributes and attaching images and icons, the graphical interface should give the user a simplified way to create files. It is attempted to make the interface as practical as possible. Therfore we made the usability analysis and follows the pronciples we worked out. The data the user can se is made from our Objects. The user Input is passed to the processes MOD.002 witch then validate it and react to the events made by the user. 

# Analysis

The graphical user interface must provide the user with a simple, intuitive way to create files. This requires the ability for the user to interactively enter information and be supported by the graphical user interface. It must be checked whether the user has entered all the required data. If this is not the case, an appropriate and specific error message must be returned to the user, so that he knows what he must do to improve this error. If other problems occur because the user does something unexpected or something that is requested by the program, but corrupts the export of the file, a specific error message must also be returned to the user.

# Design

this module follows the desing made by the used WinUI3 Framework it has a main page with different sub pages, the user can switch between these sub pages to display detaild data. All standard functions can be accest by the Main window like for example open a new file.

# Implementation

It is implemented via the WinUI3 Framework were we created different wpf objects to for fil all the requierments. WinUI3 is used to give the application a new and fresh look.

# Module Tests
**Req.-ID** | **Test suite** | **Status** 
-- | -- | -- 
LF40| TS-001 | succes
LF50| TS-001 | succes
LF60| TS-001 | succes

