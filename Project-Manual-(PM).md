|Version|Date|Author|Comment|
| -- | -- | -- | -- |
|0.1|22.09.2022|[Micheal Grote](https://github.com/michi3214)|Preliminary Setup|
|1.0|06.10.2022|[Michael Grote](https://github.com/michi3214)|Edit Content|
|1.1|16.05.2023|[Michael Grote](https://github.com/michi3214)|Update Content|

# 1. Project Assignment

## Project Objective (Output)

The aim of the project is to analyze the usability of the existing Windows standalone application “Modelling Wizard”. From this, a usability concept for the GUI is
to be developed. In addition, the existing functions are to be tested. Furthermore,
the existing source code is to be refactored. 

## Project Benefit (Outcome)

The user-friendliness is to be improved by adjustments to the GUI. Thus, the user
should later be able to use the software more intuitively. In addition, already known
errors should be eliminated. By refactoring the existing source code, maintainability
should be improved. This also results in the preservation of adaptability for the
future. 

| | |
| -- | -- |
|Customer: <br>M. Rentschler;<br>C. Holder|Project leader: <br>Robin Ziegler|
|Team members: <ul> <li>[Robin Ziegler](https://github.com/robinziegler)</li> <li>[Maximilian Trumpp](https://github.com/maximiliantrumpp)</li> <li>[Michael Grote](https://github.com/michi3214)</li><li>[Fabian Kreuzer](https://github.com/Fabiankreuzer)</li> <li>[Dana Frey](https://github.com/DanaFrey)</li><li>[Nils Hoffmann](https://github.com/HoffmannNils)</li><li>[Sophie Kirschner](https://github.com/sophiekirschner)</li></ul>|Previous developer team: <ul><li>[Linus Eickhoff](https://github.com/Rripped)</li><li>[Florian Kellermann](https://github.com/FlorianKellermann)</li><li>[Lukas Ernst](https://github.com/Cyber-Luke)</li><li>[Florian Kaiser](https://github.com/H4CK3R-01)</li><li>[Malte Horst](https://github.com/mhorst00)</li><li>[Rajkumar Pulaparthi](https://github.com/NormalParameter)</li></ul>|
|Main tasks: <ul><li>Documentation</li><li>Analysis</li><li>Design</li><li>Development</li><li>Tests</li></ul>|Milestones: <ul><li>Analysis phase</li><li>Design phase</li><li>Coding</li><li>Test phase</li><li>Presentation</li></ul>|
|Project start event: <br>Introductory lecture with project assignment|Project start date: <br> 09.September 2022| 
|Project end event: <br>Presentation of the Results|Project end date: <br>19.May 2023|


# 2. Project Context

## Initial situation and problem description

The current implementation has minor bugs and still needs a more detailed bug
analysis. In addition, the user interface has several buttons with similar functions.
This affects the usability. In addition, some menus should be moved from "Simple
Mode" to "Advanced Mode" to make it easier to use in Simple Mode. Furthermore,
a proper user manual for the software is missing.

## Temporal Project Context

|Pre-project phase| Post-project phase|
| -- | -- |
|The stand-alone application has already been developed by another team. The GUI has some small bugs, and the user friendliness can be increased even further| The existing GUI should be redesigned. The existing code should be refactored. The user manual should be extended to show all functionalities of the application. |

## Stakeholder Analysis

|Stakeholder|Potential/Chance|Conflict/Risks|Actions|
| -- | -- | -- | -- |
|Customer|Satisfaction with the new implementation.|Requests for changes during the project.|Regular communication between supplier and client.|
|Supplier|Development of a solution that meets the requirements.|Misjudgment of effort, time pressure, miscommunication|Fixed intermediate dates, regular meetings, uniform code standards|
|User|Benefit of the application, increase in efficiency, intuitive usability|Lack of understanding of the application, incorrect operations|Creation of a usability concept and testing of catching errors|


# 3. Project Organization

|Position|Description|Name|
| -- | -- | -- |
|Customer|<ul><li>Defines the project framework</li><li>Sets out the customer requirements</li></ul> |<ul><li>Rentschler, Markus  </li><li>Holder, Christian  </li></ul> |
|Project leader|<ul><li>Control of the distribution of tasks</li><li>Coordination of the members</li><li>Allocation of resources</li></ul> |Robin Ziegler|
|Project team|<ul><li>Product Manger</li><li>Test Manager</li><li>System Architect</li><li>Tech. Documentation</li><li>Developer</li><li>Graphical Designer</li></ul>|<ul><li>Maximilian Trumpp</li><li>Michael Grote</li><li>Fabian Kreuzer</li><li>Dana Frey</li><li>Nils Hoffmann</li><li>Sophie Kirschner</li></ul>|


# 4. Work Breakdown Structure (PSP)

![image](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/assets/93448865/ab9763eb-2ab7-48bd-9252-7e1b7eeef02d)




# 5. Milestones

|WP-Code|Milestone Name|Plan Date|Responsible Person|
| -- | -- | -- | -- |
|1.0|Analysis|||
|1.1|Project Manual|06.10.2022|Michael Grote|
|1.1.1|Work breakdown structure|06.10.2022|Michael Grote|
|1.1.2|GANTT|06.10.2022|Michael Grote|
|1.2|Business Case|10.10.2022|Robin Ziegler|
|1.3|Customer Requirements Specification|06.10.2022|Maximilian Trumpp|
|1.4|Usability Analysis|15.03.2023| Sophie Kirschner|.
|2.0|Design|||
|2.1|System Requirement Specification|20.10.2022|Dana Frey|
|2.2|System Architecture Specification|30.10.2022|Fabian Kreuzer|
|2.2.1|MOD.001 Views(GUI)|12.05.2023|Fabian Kreuzer|
|2.2.2|MOD.002 Processes|12.05.2023|Fabian Kreuzer|
|2.2.3|MOD.003 Objects|12.05.2023|Fabian Kreuzer|
|2.3|Usability-Concept|19.03.2023|Sophie Kirschner|
|3.0|Coding|||
|3.1|GUI-Prototype|26.03.2023|Sophie Kirschner|
|3.2|Implementation of 3.1|12.05.2023|Maximilian Trumpp|
|3.3|Bug Fixes|18.05.2023|Fabian Kreuzer|
|4.0|Tests|||
|4.1|System Test Plan|01.05.2023|Michael Grote|
|4.2|System Test Report|18.05.2023|Robin Ziegler|


# 6. Lists of Tasks and responsible person
<table>
<thead>
  <tr>
    <th>Person</th>
    <th>Category</th>
    <th>Tasks</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>
        Robin Ziegler<br/>
        Position:  Project Leader<br/>
        GitHub-Name: <a href="https://github.com/robinziegler">robinziegler</a>
    </td>
    <td>
        Documentation, <br />
        Organization
    </td>
    <td>
        <ul>
        <li>Business Case</li>
        <li>Organization of GitHub</li>
        <li>Contact person to the Customer</li>
        <li>Software Test Report</li>
        </ul>
    </td>
  </tr>
  <tr>
    <td rowspan="2">
        Maximilian Trumpp<br/>
        Position:  Product Manager<br/>
        GitHub-Name: <a href="https://github.com/maximiliantrumpp">maximiliantrumpp</a>
    </td>
    <td>
    Documentation
    </td>
    <td>
        <ul>
            <li>
                Customer Requirements Specification
            </li>
            <li>
                Contact person to the customer
            </li>
        </ul>
    </td>
  </tr>
  <tr>
    <td>
        Development
    </td>
    <td>
        <ul>
            <li>Implementation of the new GUI</li>
            <li>Backend Implementation</li>
        </ul>
    </td>
  </tr>
  <tr>
    <td rowspan="2">
        Michael Grote<br/>
        Position:  Test Manager<br/>
        GitHub-Name: <a href="https://github.com/michi3214">michi3214</a>
    </td>
    <td>Documentation</td>
    <td>
        <ul>
            <li>Project Manual</li>
            <li>Software Test Plan</li>
        </ul>
    </td>
  </tr>
  <tr>
    <td>
        Development
    </td>
    <td>
        <ul>
            <li>Implementation of the new GUI</li>
        </ul>
    </td>
  </tr>
  <tr>
    <td rowspan="2">
        Fabian Kreuzer<br/>
        Position: System Architect<br/>
        GitHub-Name: <a href="https://github.com/Fabiankreuzer">Fabiankreuzer</a>
    </td>
    <td>Documentation</td>
    <td>
        <ul>
            <li>System Architecture Specification</li>
        </ul>
    </td>
  </tr>
  <tr>
    <td>
        Development
    </td>
    <td>
        <ul>
            <li>Implementation of the new GUI</li>
            <li>Backend Implementation</li>
        </ul>
    </td>
  </tr>
  <tr>
    <td rowspan="2">
        Dana Frey<br/>
        Position:  Tech. Documentation<br/>
        GitHub-Name: <a href="https://github.com/DanaFrey">DanaFrey</a>
    </td>
    <td>Documentation</td>
    <td>
        <ul>
            <li>System Requirements Specification</li>
            <li>Meeting Minutes</li>
        </ul>
    </td>
  </tr>
  <tr>
    <td>
        Development
    </td>
    <td>
        <ul>
            <li>Implementation of the new GUI</li>
        </ul>
    </td>
  </tr>
  <tr>
    <td rowspan="2">
        Nils Hoffmann<br/>
        Position: Developer<br/>
        GitHub-Name: <a href="https://github.com/HoffmannNils">HoffmannNils</a>
    </td>
    <td>Documentation</td>
    <td>
        <ul>
            <li>User Manual</li>
        </ul>
    </td>
  </tr>
  <tr>
    <td>
        Development
    </td>
    <td>
        <ul>
            <li>Implementation of the new GUI</li>
        </ul>
    </td>
  </tr>
  <tr>
    <td>
       Sophie Kirschner<br/>
        Position: Graphical Designer<br/>
        GitHub-Name: <a href="https://github.com/sophiekirschner">sophiekirschner</a>
    </td>
    <td>Documentation</td>
    <td>
        <ul>
            <li>Usability Analysis</li>
            <li>Usability Concept</li>
        </ul>
    </td>
  </tr>
</tbody>
</table>



# 7. GANTT-Chart
The original GANT-Chart could be found [here](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/tr
ee/master/PROJECT/PM). 

## First part of the project:

![image](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/assets/93448865/03c9e177-ad02-40e0-adee-6e3254bffd1f)


## Second part of the project:

![image](https://github.com/robinziegler/TINF21C_Team4_Modelling_Wizard_Improvements/assets/93448865/89314bb8-3f92-4ad5-a1fc-818545e267ec)



# 8. Risks

## Financial Risk:
Due to delays in development or unforeseen bugs, the development effort could increase. The higher development effort would increase personal costs.
### Actions:
By distributing development tasks among different team members, some processes can be performed more efficiently.

## Planning Risk:
Time schedules might have been planned too tightly.
### Actions:
For unexpected development efforts, a team member should act as a floater. In addition, certain buffers should be built into the schedules. 
## Technical Risk: 
Since development has already been started by a previous team, our team needs to get familiar with the existing code first. The programming language C# is only known to a limited extent in our team.
### Actions:
A good familiarization with the existing project and the used programming language is necessary. In this context it is useful to get used to the existing documentation. 
## Legal Risk: 
Due to the use of software from other developers, attention to possible legal conditions is necessary.
### Actions:
When using components from other developers, attention must be paid to possible licenses and plagiarism must be avoided as much as possible. 
## Personal Risk:
Significant problems could arise due to possible staff absences. The spontaneous loss of a team member would compromise the scheduled completion. 
### Actions:
By distributing development among multiple team members, the impact of a team member leaving can be better hedged. 

# 9. Changes during the project
After analyzing the existing application, it was decided to discard the application
and make a new implementation. This was to reduce the development effort. This
also allowed the use of a new framework, which simplified the implementation of a
more modern GUI. <br />
In addition, there was a personnel change during the project. Sophie Kirschner
joined the team. 
