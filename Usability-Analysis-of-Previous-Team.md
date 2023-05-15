# Change History

|Version|Date|Author|Comment|
| -- | -- | -- | -- |
|0.1|16.03.2023|[Sophie Kirschner](https://github.com/sophiekirschner)|Initial setup|
|1.0|04.05.2023|[Sophie Kirschner](https://github.com/sophiekirschner)|Improvements|
|1.1|15.05.2023|[Sophie Kirschner](https://github.com/sophiekirschner)|Final Improvements|

# 1. Introduction
The analysis was based on the DIN EN ISO 9241 guidelines with a special focus on part 110 – “Grundsätze der Dialoggestaltung”. In this, there are seven principles that play a key role in ensuring usability: Task appropriateness, self-descriptiveness, conformity to expectations, controllability, individualizability, conduciveness to learning, error tolerance.

This usability analysis was created by using the methods of “Thinking Aloud” and a question sheet. The sheets are available at: 
https://github.com/users/robinziegler/projects/1?pane=issue&itemId=13232065

The issues with the previous Software are summarized in the following.

# 2. Navigation Bar

## 2.1 File Menu
![image](https://user-images.githubusercontent.com/96117790/236134375-ec4b22cb-1b21-4197-a3d8-d14547710638.png)

_Picture 1: File Menu_

* Issue 1: “Save and Close File” unnecessarily redundant

* Issue 2: “Open” and „Import” provide the same feature

* Issue 3: “Load Library” fits better in “Libraries” menu

## 2.2 Options Menu
![image](https://user-images.githubusercontent.com/96117790/236134606-1ece96e4-89e7-424b-aae7-0728c30ca4af.png)

_Picture 2: Options Menu_

* Issue: No indicator, which mode/file is currently active (no self-descriptiveness)

## 2.3 Input Fields
![image](https://user-images.githubusercontent.com/96117790/236134725-b25876de-d037-4202-95e1-8f8cbf678a16.png)

_Picture 3: Input fields in navigation bar_

* Issue: Unnecessary function in navigation bar, confusing for user

## 2.4 Help Menu
![image](https://user-images.githubusercontent.com/96117790/236134842-7a94247c-0881-4024-9144-2445601c94f6.png)

_Picture 4: Help Menu_

* Issue: “About” doesn’t suit the term “Help”


# 3. Generic Data

![Screenshot 2023-05-15 122632](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/assets/96117790/1bec4f87-c83a-44c4-a2b4-5250513f52d3)

_Picture 5: Generic Data Overview_

* Issue 1: User has to click on additional button to expand prefilled “Attributes” sheet

* Issue 2: Display of “Role Class Library” unnecessary for basic usage

* Issue 3: Display of “Interface Class Library” unnecessary for “General Data” tab, because it provides no purpose at this position

* Issue 4: No explanation on the usage of libraries for unexperienced users (adding a library to the table with the drag and drop system is unexplained and difficult to utilize; no self-descriptiveness and learning facilitation) 

* Issue 5: No purpose of first column in “Generic Information” table

* Issue 6: Display of selected table entry below the table unnecessary (redundant)


![image](https://user-images.githubusercontent.com/96117790/236135301-49d8efb1-38c6-4259-8bdd-d74940cbff4c.png)

_Picture 6: Generic Data Attributes in advanced mode_


* Issue 7: “Attributes” sheet in advanced mode: “DataType” unrestricted editing through the user can cause problems (no preventive error tolerance)


# 4. Interfaces

![Screenshot 2023-05-15 122527](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/assets/96117790/92fafd2c-8e0c-40a8-abbc-9d0281442ae0)

_Picture 7: Interfaces Overview_

* Issue 1: User has to click on additional button to expand prefilled “Attributes” sheet

* Issue 2: Display of “Interface Class Library” unnecessary for basic usage

* Issue 3: Display of “Role Class Library” unnecessary for “Interfaces” tab, because it provides no purpose at this position

* Issue 4: No explanation on the usage of libraries for unexperienced users (adding a library to the table with the drag and drop system is unexplained and difficult to utilize; no self-descriptiveness and learning facilitation) 

* Issue 5: No purpose of first column in “Interfaces” table

* Issue 6: Display of selected table entry below the table unnecessary (redundancy)

* Issue 7: “Attributes” sheet in advanced mode: “DataType” unrestricted editing through the user can cause problems (no preventive error tolerance)


# 5. Attachments

![Screenshot 2023-05-15 122425](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/assets/96117790/801feb9e-2d21-4e9e-9dd1-d4fcf3c26914)

_Picture 8: Attachments Overview_

* Issue 1: Display of “Role Class Library” and “Interface Class Library” unnecessary for “Attachments” tab, because it provides no purpose at this position

* Issue 2: The form for adding attachments is not user-friendly. To activate the form, the add button must be pressed, which is not communicated

* Issue 3: No purpose of first column in table


# 6. General Issues

* Issue 1: No dark mode and individual sizing option (no individualizability)

* Issue 2: Unattractive color theme and no clear marking of which tab you are in (Generic Data, Interfaces or Attachments)

* Issue 3: Generally old look and feel



