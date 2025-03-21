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