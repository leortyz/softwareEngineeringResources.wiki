##  Objectives
* Use Checkstyle as a code quality metric tool to detect and enforce Java coding standards.
* Obtain a html report with the different detected issues in the code using Maven.

## Requirements
* Eclipse IDE for Java Developers >= 2021‑03  [Download from Eclipse](https://www.eclipse.org/downloads/) || [Get executable](https://espolec-my.sharepoint.com/:u:/g/personal/leortiz_espol_edu_ec/ETUYAEgzioFGr6ebipDq9t4Be3rfRbQMDC9GLVLhfJZfcQ?e=ezBHmR)
* [Git](https://git-scm.com/downloads)
## Introduction
Checkstyle is an open-source tool that enforces coding conventions and best practice rules for Java code. It automates the process of checking Java code to spare humans of this boring (but important) task. This makes it ideal for projects that want to enforce a coding standard.
Checkstyle can check many aspects of your source code. It can find class design problems, method design problems. It also can check code layout, formatting issues and generate project-wide reports that summarize the breaches found. Checkstyle provides many checks that you can apply to your source code:
* Annotations
* Block Checks
* Class Design
* Coding
* Headers
* Imports
* Javadoc Comments
* Metrics
* Miscellaneous
* Modifiers
* Naming Conventions
* Regexp
* Size Violations
* Whitespace
<br />

There are several ways to use this tool, including the command line and build automation tools. In this lab, Eclipse will be used in conjunction with Maven to facilitate the use of Checkstyle.
## Activity
### Part 1: Install Maven for Eclipse. 
Most Eclipse download include the maven tooling already. If it is missing in your installation, follow these steps, otherwise jump to part two:
1. Open the plugin installation window by selecting the “help >> Install new software”. <br />
![Install new software](https://github.com/leortyz/softwareEngineeringResources/blob/main/images/Picture1.PNG)
2. Click on add and type Maven for the name and [http://download.eclipse.org/releases/neon](http://download.eclipse.org/releases/neon) for the location.<br />
![Maven neon](https://github.com/leortyz/softwareEngineeringResources/blob/main/images/Picture2.PNG)
3. Click “Add” again and wait until the process finishes. <br />
4. Check “Maven Integration for Eclipse” under “General Purpose Tools”. <br />
![m2e](https://github.com/leortyz/softwareEngineeringResources/blob/main/images/Picture3.PNG)
### Part 2: Install the Eclipse Checkstyle plug-in
1. Open the plugin installation window by selecting the “help >> Install new software”
2. Click on aAdd and type Checkstyle for the name and 
[http://eclipse-cs.sourceforge.net/update](http://eclipse-cs.sourceforge.net/) for the location.
3. Click “Add” again and wait until the process finishes. 
4. Check “Checkstyle” and “Extension for eclipse-cs plugin with additional Checks”


