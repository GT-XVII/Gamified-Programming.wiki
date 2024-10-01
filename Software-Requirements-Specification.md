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

![Use Case Diagram](./UseCaseDiagramPythonGame.png)

- Green: Planned till December
- Yellow: Planned till future releases

### 2.3 Technology Stack

**Frontend**:
- **htmx**
- **HTML5**
- **Python**

**Backend**:
- **Node.js**
- **Express.js**
- **SQLite**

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



