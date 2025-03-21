# Python Leaning Game  - Software Requirements Specification 

## Proof of Version Control

The project documentation and version control are managed on the project’s wiki. All changes to the Software Requirements Specification (SRS) and other project documentation can be found here:

- [Python Game Wiki](https://github.com/GT-XVII/Gamified-Programming/wiki)

Please refer to the wiki page for the latest version and changes.



## Table of contents
- [Table of contents](#table-of-contents)
- [Introduction](#1-introduction)
    - [Purpose](#11-purpose)
    - [Scope](#12-scope)
    - [Definitions, Acronyms and Abbreviations](#13-definitions-acronyms-and-abbreviations)
    - [References](#14-references)
    - [Overview](#15-overview)
- [Overall Description](#2-overall-description)
    - [Vision](#21-vision)
    - [Use Case Diagram](#22-use-case-diagram)
    - [Technology Stack](#23-technology-stack)
- [Specific Requirements](#3-specific-requirements)
    - [Functionality](#31-functionality)
    - [Usability](#32-usability)
    - [Reliability](#33-reliability)
    - [Performance](#34-performance)
    - [Supportability](#35-supportability)
    - [Design Constraints](#36-design-constraints)
    - [Online User Documentation and Help System Requirements](#37-on-line-user-documentation-and-help-system-requirements)
    - [Purchased Components](#purchased-components)
    - [Interfaces](#39-interfaces)
    - [Licensing Requirements](#310-licensing-requirements)
    - [Legal, Copyright And Other Notices](#311-legal-copyright-and-other-notices)
    - [Applicable Standards](#312-applicable-standards)
- [Supporting Information](#4-supporting-information)

## 1. Introduction

### 1.1 Purpose
This Software Requirements Specification (SRS) describes all specifications for the **Interactive Python Game**. It outlines the vision, features, and development boundary conditions of this project.

### 1.2 Scope
The **Interactive Python Game** is aimed at teaching basic Python programming concepts interactively.  
The user of this application will learn programming through interactive quizzes, coding challenges, and feedback.  
Planned subsystems are:
- **Content Loader**: Loads and parses JSON files for each Python topic.
- **Content Processor**: Categorizes and iterates over JSON elements.
- **Input Collector**: Gathers player inputs from quizzes and coding tasks.
- **Solution Validator**: Compares user inputs with stored solutions.
- **Feedback Generator**: Provides feedback based on player responses.

### 1.3 Definitions, Acronyms, and Abbreviations
| Abbreviation | Explanation                            |
| -----------  | -------------------------------------- |
| SRS          | Software Requirements Specification    |
| UCD          | Use Case Diagram                       |
| UC           | Use Case                               |
| JSON         | JavaScript Object Notation             |
| UI/UX        | User Interface / User Experience       |
| n/a          | not applicable                         |
| tbd          | to be determined                       |

### 1.4 References
| Title                                                              | Date       | Publishing organization   |
| ------------------------------------------------------------------- |:----------:| ------------------------- |
| [Python Game Website](https://semester3.wixsite.com/gamifiedprogramming)         | 01.10.2024 | Python Game Team          |

### 1.5 Overview
This document provides a detailed overview of the project, including its vision, use case diagram, and the technology stack. In the next sections, we will present the specific functional, non-functional, and design constraints required for this project.

## 2. Overall Description

### 2.1 Vision
The vision is to build an interactive platform for learning Python programming. The game´s goal is to introduce fundamental programming concepts, such as booleans, through explanations, examples, quizzes, and instant feedback.

![Usecase Diagram] (<svg xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink" version="1.1" width="506px" viewBox="-0.5 -0.5 506 252" content="&lt;mxfile host=&quot;app.diagrams.net&quot; agent=&quot;Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/125.0.0.0 Safari/537.36&quot; version=&quot;24.7.17&quot;&gt;&#10;  &lt;diagram name=&quot;Page-1&quot; id=&quot;dnF-0yZehz55sfoQ67Gt&quot;&gt;&#10;    &lt;mxGraphModel dx=&quot;2390&quot; dy=&quot;1577&quot; grid=&quot;1&quot; gridSize=&quot;10&quot; guides=&quot;1&quot; tooltips=&quot;1&quot; connect=&quot;1&quot; arrows=&quot;1&quot; fold=&quot;1&quot; page=&quot;1&quot; pageScale=&quot;1&quot; pageWidth=&quot;827&quot; pageHeight=&quot;1169&quot; math=&quot;0&quot; shadow=&quot;0&quot;&gt;&#10;      &lt;root&gt;&#10;        &lt;mxCell id=&quot;0&quot; /&gt;&#10;        &lt;mxCell id=&quot;1&quot; parent=&quot;0&quot; /&gt;&#10;        &lt;mxCell id=&quot;VYUDmTGaUe2m5UtqUD24-2&quot; value=&quot;User&quot; style=&quot;shape=umlActor;verticalLabelPosition=bottom;verticalAlign=top;html=1;&quot; vertex=&quot;1&quot; parent=&quot;1&quot;&gt;&#10;          &lt;mxGeometry x=&quot;100&quot; y=&quot;390&quot; width=&quot;30&quot; height=&quot;60&quot; as=&quot;geometry&quot; /&gt;&#10;        &lt;/mxCell&gt;&#10;        &lt;mxCell id=&quot;VYUDmTGaUe2m5UtqUD24-5&quot; value=&quot;Choose Lesson&quot; style=&quot;ellipse;whiteSpace=wrap;html=1;&quot; vertex=&quot;1&quot; parent=&quot;1&quot;&gt;&#10;          &lt;mxGeometry x=&quot;240&quot; y=&quot;390&quot; width=&quot;140&quot; height=&quot;70&quot; as=&quot;geometry&quot; /&gt;&#10;        &lt;/mxCell&gt;&#10;        &lt;mxCell id=&quot;VYUDmTGaUe2m5UtqUD24-6&quot; value=&quot;&quot; style=&quot;endArrow=none;html=1;edgeStyle=orthogonalEdgeStyle;rounded=0;entryX=0;entryY=0.5;entryDx=0;entryDy=0;&quot; edge=&quot;1&quot; parent=&quot;1&quot; target=&quot;VYUDmTGaUe2m5UtqUD24-5&quot;&gt;&#10;          &lt;mxGeometry relative=&quot;1&quot; as=&quot;geometry&quot;&gt;&#10;            &lt;mxPoint x=&quot;130&quot; y=&quot;430&quot; as=&quot;sourcePoint&quot; /&gt;&#10;            &lt;mxPoint x=&quot;290&quot; y=&quot;430&quot; as=&quot;targetPoint&quot; /&gt;&#10;          &lt;/mxGeometry&gt;&#10;        &lt;/mxCell&gt;&#10;        &lt;mxCell id=&quot;VYUDmTGaUe2m5UtqUD24-7&quot; value=&quot;parent&quot; style=&quot;edgeLabel;resizable=0;html=1;align=left;verticalAlign=bottom;&quot; connectable=&quot;0&quot; vertex=&quot;1&quot; parent=&quot;VYUDmTGaUe2m5UtqUD24-6&quot;&gt;&#10;          &lt;mxGeometry x=&quot;-1&quot; relative=&quot;1&quot; as=&quot;geometry&quot; /&gt;&#10;        &lt;/mxCell&gt;&#10;        &lt;mxCell id=&quot;VYUDmTGaUe2m5UtqUD24-8&quot; value=&quot;child&quot; style=&quot;edgeLabel;resizable=0;html=1;align=right;verticalAlign=bottom;&quot; connectable=&quot;0&quot; vertex=&quot;1&quot; parent=&quot;VYUDmTGaUe2m5UtqUD24-6&quot;&gt;&#10;          &lt;mxGeometry x=&quot;1&quot; relative=&quot;1&quot; as=&quot;geometry&quot; /&gt;&#10;        &lt;/mxCell&gt;&#10;        &lt;mxCell id=&quot;VYUDmTGaUe2m5UtqUD24-9&quot; value=&quot;Backend&quot; style=&quot;shape=umlActor;verticalLabelPosition=bottom;verticalAlign=top;html=1;&quot; vertex=&quot;1&quot; parent=&quot;1&quot;&gt;&#10;          &lt;mxGeometry x=&quot;520&quot; y=&quot;220&quot; width=&quot;30&quot; height=&quot;60&quot; as=&quot;geometry&quot; /&gt;&#10;        &lt;/mxCell&gt;&#10;        &lt;mxCell id=&quot;VYUDmTGaUe2m5UtqUD24-12&quot; value=&quot;Choose Lesson&quot; style=&quot;ellipse;whiteSpace=wrap;html=1;&quot; vertex=&quot;1&quot; parent=&quot;1&quot;&gt;&#10;          &lt;mxGeometry x=&quot;465&quot; y=&quot;340&quot; width=&quot;140&quot; height=&quot;70&quot; as=&quot;geometry&quot; /&gt;&#10;        &lt;/mxCell&gt;&#10;      &lt;/root&gt;&#10;    &lt;/mxGraphModel&gt;&#10;  &lt;/diagram&gt;&#10;&lt;/mxfile&gt;&#10;" onclick="(function(svg){var src=window.event.target||window.event.srcElement;while (src!=null&amp;&amp;src.nodeName.toLowerCase()!='a'){src=src.parentNode;}if(src==null){if(svg.wnd!=null&amp;&amp;!svg.wnd.closed){svg.wnd.focus();}else{var r=function(evt){if(evt.data=='ready'&amp;&amp;evt.source==svg.wnd){svg.wnd.postMessage(decodeURIComponent(svg.getAttribute('content')),'*');window.removeEventListener('message',r);}};window.addEventListener('message',r);svg.wnd=window.open('https://viewer.diagrams.net/?client=1&amp;page=0&amp;edit=_blank');}}})(this);" style="cursor:pointer;max-width:100%;max-height:252px;"><defs/><g><g data-cell-id="0"><g data-cell-id="1"><g data-cell-id="VYUDmTGaUe2m5UtqUD24-2"><g><ellipse cx="15" cy="177.5" rx="7.5" ry="7.5" fill="rgb(255, 255, 255)" stroke="rgb(0, 0, 0)" pointer-events="all"/><path d="M 15 185 L 15 210 M 15 190 L 0 190 M 15 190 L 30 190 M 15 210 L 0 230 M 15 210 L 30 230" fill="none" stroke="rgb(0, 0, 0)" stroke-miterlimit="10" pointer-events="all"/></g><g><g transform="translate(-0.5 -0.5)"><switch><foreignObject pointer-events="none" width="100%" height="100%" requiredFeatures="http://www.w3.org/TR/SVG11/feature#Extensibility" style="overflow: visible; text-align: left;"><div xmlns="http://www.w3.org/1999/xhtml" style="display: flex; align-items: unsafe flex-start; justify-content: unsafe center; width: 1px; height: 1px; padding-top: 237px; margin-left: 15px;"><div data-drawio-colors="color: rgb(0, 0, 0); " style="box-sizing: border-box; font-size: 0px; text-align: center;"><div style="display: inline-block; font-size: 12px; font-family: Helvetica; color: rgb(0, 0, 0); line-height: 1.2; pointer-events: all; white-space: nowrap;">User</div></div></div></foreignObject><text x="15" y="249" fill="rgb(0, 0, 0)" font-family="&quot;Helvetica&quot;" font-size="12px" text-anchor="middle">User</text></switch></g></g></g><g data-cell-id="VYUDmTGaUe2m5UtqUD24-5"><g><ellipse cx="210" cy="205" rx="70" ry="35" fill="rgb(255, 255, 255)" stroke="rgb(0, 0, 0)" pointer-events="all"/></g><g><g transform="translate(-0.5 -0.5)"><switch><foreignObject pointer-events="none" width="100%" height="100%" requiredFeatures="http://www.w3.org/TR/SVG11/feature#Extensibility" style="overflow: visible; text-align: left;"><div xmlns="http://www.w3.org/1999/xhtml" style="display: flex; align-items: unsafe center; justify-content: unsafe center; width: 138px; height: 1px; padding-top: 205px; margin-left: 141px;"><div data-drawio-colors="color: rgb(0, 0, 0); " style="box-sizing: border-box; font-size: 0px; text-align: center;"><div style="display: inline-block; font-size: 12px; font-family: Helvetica; color: rgb(0, 0, 0); line-height: 1.2; pointer-events: all; white-space: normal; overflow-wrap: normal;">Choose Lesson</div></div></div></foreignObject><text x="210" y="209" fill="rgb(0, 0, 0)" font-family="&quot;Helvetica&quot;" font-size="12px" text-anchor="middle">Choose Lesson</text></switch></g></g></g><g data-cell-id="VYUDmTGaUe2m5UtqUD24-6"><g><path d="M 30 210 L 85.5 210.5 L 85.5 205 L 140 205" fill="none" stroke="rgb(0, 0, 0)" stroke-miterlimit="10" pointer-events="stroke"/></g><g data-cell-id="VYUDmTGaUe2m5UtqUD24-7"><g><g transform="translate(-0.5 -0.5)"><switch><foreignObject pointer-events="none" width="100%" height="100%" requiredFeatures="http://www.w3.org/TR/SVG11/feature#Extensibility" style="overflow: visible; text-align: left;"><div xmlns="http://www.w3.org/1999/xhtml" style="display: flex; align-items: unsafe flex-end; justify-content: unsafe flex-start; width: 1px; height: 1px; padding-top: 209px; margin-left: 32px;"><div data-drawio-colors="color: rgb(0, 0, 0); background-color: rgb(255, 255, 255); " style="box-sizing: border-box; font-size: 0px; text-align: left;"><div style="display: inline-block; font-size: 11px; font-family: Helvetica; color: rgb(0, 0, 0); line-height: 1.2; pointer-events: all; background-color: rgb(255, 255, 255); white-space: nowrap;">parent</div></div></div></foreignObject><text x="32" y="209" fill="rgb(0, 0, 0)" font-family="&quot;Helvetica&quot;" font-size="11px">parent</text></switch></g></g></g><g data-cell-id="VYUDmTGaUe2m5UtqUD24-8"><g><g transform="translate(-0.5 -0.5)"><switch><foreignObject pointer-events="none" width="100%" height="100%" requiredFeatures="http://www.w3.org/TR/SVG11/feature#Extensibility" style="overflow: visible; text-align: left;"><div xmlns="http://www.w3.org/1999/xhtml" style="display: flex; align-items: unsafe flex-end; justify-content: unsafe flex-end; width: 1px; height: 1px; padding-top: 204px; margin-left: 139px;"><div data-drawio-colors="color: rgb(0, 0, 0); background-color: rgb(255, 255, 255); " style="box-sizing: border-box; font-size: 0px; text-align: right;"><div style="display: inline-block; font-size: 11px; font-family: Helvetica; color: rgb(0, 0, 0); line-height: 1.2; pointer-events: all; background-color: rgb(255, 255, 255); white-space: nowrap;">child</div></div></div></foreignObject><text x="139" y="204" fill="rgb(0, 0, 0)" font-family="&quot;Helvetica&quot;" font-size="11px" text-anchor="end">child</text></switch></g></g></g></g><g data-cell-id="VYUDmTGaUe2m5UtqUD24-9"><g><ellipse cx="435" cy="7.5" rx="7.5" ry="7.5" fill="rgb(255, 255, 255)" stroke="rgb(0, 0, 0)" pointer-events="all"/><path d="M 435 15 L 435 40 M 435 20 L 420 20 M 435 20 L 450 20 M 435 40 L 420 60 M 435 40 L 450 60" fill="none" stroke="rgb(0, 0, 0)" stroke-miterlimit="10" pointer-events="all"/></g><g><g transform="translate(-0.5 -0.5)"><switch><foreignObject pointer-events="none" width="100%" height="100%" requiredFeatures="http://www.w3.org/TR/SVG11/feature#Extensibility" style="overflow: visible; text-align: left;"><div xmlns="http://www.w3.org/1999/xhtml" style="display: flex; align-items: unsafe flex-start; justify-content: unsafe center; width: 1px; height: 1px; padding-top: 67px; margin-left: 435px;"><div data-drawio-colors="color: rgb(0, 0, 0); " style="box-sizing: border-box; font-size: 0px; text-align: center;"><div style="display: inline-block; font-size: 12px; font-family: Helvetica; color: rgb(0, 0, 0); line-height: 1.2; pointer-events: all; white-space: nowrap;">Backend</div></div></div></foreignObject><text x="435" y="79" fill="rgb(0, 0, 0)" font-family="&quot;Helvetica&quot;" font-size="12px" text-anchor="middle">Backe...</text></switch></g></g></g><g data-cell-id="VYUDmTGaUe2m5UtqUD24-12"><g><ellipse cx="435" cy="155" rx="70" ry="35" fill="rgb(255, 255, 255)" stroke="rgb(0, 0, 0)" pointer-events="all"/></g><g><g transform="translate(-0.5 -0.5)"><switch><foreignObject pointer-events="none" width="100%" height="100%" requiredFeatures="http://www.w3.org/TR/SVG11/feature#Extensibility" style="overflow: visible; text-align: left;"><div xmlns="http://www.w3.org/1999/xhtml" style="display: flex; align-items: unsafe center; justify-content: unsafe center; width: 138px; height: 1px; padding-top: 155px; margin-left: 366px;"><div data-drawio-colors="color: rgb(0, 0, 0); " style="box-sizing: border-box; font-size: 0px; text-align: center;"><div style="display: inline-block; font-size: 12px; font-family: Helvetica; color: rgb(0, 0, 0); line-height: 1.2; pointer-events: all; white-space: normal; overflow-wrap: normal;">Choose Lesson</div></div></div></foreignObject><text x="435" y="159" fill="rgb(0, 0, 0)" font-family="&quot;Helvetica&quot;" font-size="12px" text-anchor="middle">Choose Lesson</text></switch></g></g></g></g></g></g><switch><g requiredFeatures="http://www.w3.org/TR/SVG11/feature#Extensibility"/><a transform="translate(0,-5)" xlink:href="https://www.drawio.com/doc/faq/svg-export-text-problems" target="_blank"><text text-anchor="middle" font-size="10px" x="50%" y="100%">Text is not SVG - cannot display</text></a></switch></svg>)

### 2.2 Use Case Diagram

![UseCase-GamifiedProgramming-Gamified Programming  drawio](https://github.com/user-attachments/assets/5519f463-453b-4f73-89d3-16529b3ad964)

- Blue: Semester 3
- Green: Semester 4

### 2.3 Technology Stack

Front end:
* tsx
* jsx 
* python

Backend:
* React
* Node.js
* Express.js
* SQLite
* Firebase


## 3. Specific Requirements

### 3.1 Functionality
The primary functionalities are described in the Use Case Diagram and will include:
- ADD
- **Interactive quizzes**: Offer users the ability to test their knowledge.
- **Input validation**: Compare user input with predefined solutions.
- **Providing feedback**: Show results for correct and incorrect answers.

#### 3.1.1 User Input Collection
Users will input their answers for quizzes. Their input will be collected and processed for validation.

#### 3.1.2 Providing Feedback
After submitting answers, the system will provide feedback.

### 3.2 Usability
The interface will be intuitive and user-friendly, allowing users to navigate through new information and quizzes easily.

#### 3.2.1 No Training Required
Users should be able to use the platform without prior training in Python or having to go through tutorials for the game itself.

### 3.3 Reliability

#### 3.3.1 Availability
not applicable (n/a)

#### 3.3.2  Data Integrity
We want to make sure no progress is lost , by using methods such as :  regular automated backups of all essential data and detailed error logs and saving data in real-time

### 3.4 Performance

#### 3.4.1 Response Time
Feedback will be provided to the user 

### 3.5 Supportability

#### 3.5.1
To ensure that the code is easy to maintain and expand upon, standart coding practices such as clean code should be followed 

#### 3.5.2 Version Control
The project will be managed using Git to ensure version control.
Branches will be used fornew features, bug fixes etc.
Commits with meaningful messages describing what changes have been made and Pull Requests and Code Reviews before being merged into the main branch will also be utilized.

### 3.6  Design Constraints

#### 3.6.1 Frontend Constraints
htmx: The frontend will use htmx for dynamic content interaction. This allows us to update portions of the page without requiring full-page reloads, providing a smoother user experience, especially for quizzes and feedback.
This also reduces reliance on JavaScript for interactivity

HTML5: HTML5 will be used to structure the interface. 

Python :  handle some of the logic on the frontend, helping process user input and show dynamic content.

#### 3.6.2 Backend Constraints

Node.js : The backend will run on Node.js to handle requests from the frontend, such as submitting quizzes.
Node.js is good at handling lots of users at the same time.

Express.js: We’ll use Express.js as the framework to organize our server and set up routes. These routes will handle things like loading lessons or checking quiz answers.

SQLite: We’ll store user data, like quiz results and progress, in a SQLite database. SQLite is easy to set up

#### 3.6.3 Interaction between Frontend and Backend 
API Endpoints: The backend (Node.js) will have API routes to manage content loading, quiz submissions, and saving user progress. The frontend will send requests to these routes and get the needed data in return.

SQLite: SQLite will store user progress, quiz answers, and other important data. The backend will use SQL queries to retrieve and update this information.

JSON Content Loader: The educational content will be stored in JSON format. The backend will send this information to the frontend for display.

HTTP/HTTPS Protocol: All data will be sent between the frontend and backend using HTTP/HTTPS, ensuring secure communication.


#### 3.6.4 Platform Constraints
The game should work across all modern web browsers (e.g., Chrome, Firefox, Safari). This means we have to make sure that all the features, such as quizzes and feedback, function smoothly on different browsers.
The design should also be able to adapt to mobile phones, and ensure a good user experience on any device.

### 3.7 Online User Documentation and Help System Requirements

#### 3.7.1 FAQ
The app will include a "Frequently Asked Questions" (FAQ) section to help users with common questions about the game

### 3.8 Purchased Components
(n/a)

### 3.9 Interfaces

#### 3.9.1 User Interfaces
Quiz and Feedback Interface: Users will answer quizzes and coding challenges and get feedback instantly. 
This screen will be  easy to navigate, having areas to input answers and a submit button.

Progress Dashboard: Users will have a dashboard that tracks their progress, showing which chapters they’ve completed and how well they’ve done on quizzes. They can also revisit previous quizzes to view feedback.

Content Display: The educational content will be displayed before each quiz. 

#### 3.9.2 Hardware Interfaces
(n/a)

### 3.10 Licensing Requirements
(tbd)

### 3.11 Legal, Copyright, and Other Notices
(tbd)

### 3.12 Applicable Standards
- Clean code standards for Python and Node.js.

## 4 Use Case Diagram
![UseCaseDiagram drawio](https://github.com/user-attachments/assets/eaa8318b-cbaa-4649-8ad3-75a6ba3cf531)


## 5 Class diagram

https://semester3.wixsite.com/gamifiedprogramming/post/overall-class-diagram

## 5. Supporting Information
For more information, visit the project repository or documentation page.