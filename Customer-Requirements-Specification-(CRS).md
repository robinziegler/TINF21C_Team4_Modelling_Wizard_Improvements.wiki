# Table of contents
<!-- toc -->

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

# 3. Business Process


# 4. Use Cases
|Related Business Process|<>|
|--|--|
|||
# 5. Features

# 6. Other Product Characteristics

# 7. Prototype of the UI 
## 7.1 Prototype of the UI in easy mode

## 7.2 Prototype of the UI in advanced mode



