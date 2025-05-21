<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Software Architecture Document</h1>
<h1>Table of Contents</h1>
<ul>
<li>
<p><a href="https://chatgpt.com/c/682e187e-ed34-8004-a80a-788f1da6cc0d#1-introduction">1. Introduction</a></p>
<ul>
<li>
<p><a href="https://chatgpt.com/c/682e187e-ed34-8004-a80a-788f1da6cc0d#11-purpose">1.1 Purpose</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/682e187e-ed34-8004-a80a-788f1da6cc0d#12-scope">1.2 Scope</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/682e187e-ed34-8004-a80a-788f1da6cc0d#13-definitions-acronyms-and-abbreviations">1.3 Definitions, Acronyms and Abbreviations</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/682e187e-ed34-8004-a80a-788f1da6cc0d#14-references">1.4 References</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/682e187e-ed34-8004-a80a-788f1da6cc0d#15-overview">1.5 Overview</a></p>
</li>
</ul>
</li>
<li>
<p><a href="https://chatgpt.com/c/682e187e-ed34-8004-a80a-788f1da6cc0d#2-architectural-representation">2. Architectural Representation</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/682e187e-ed34-8004-a80a-788f1da6cc0d#3-architectural-goals-and-constraints">3. Architectural Goals and Constraints</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/682e187e-ed34-8004-a80a-788f1da6cc0d#4-use-case-view">4. Use-Case View</a></p>
<ul>
<li>
<p><a href="https://chatgpt.com/c/682e187e-ed34-8004-a80a-788f1da6cc0d#41-use-case-realizations">4.1 Use-Case Realizations</a></p>
</li>
</ul>
</li>
<li>
<p><a href="https://chatgpt.com/c/682e187e-ed34-8004-a80a-788f1da6cc0d#5-logical-view">5. Logical View</a></p>
<ul>
<li>
<p><a href="https://chatgpt.com/c/682e187e-ed34-8004-a80a-788f1da6cc0d#51-overview">5.1 Overview</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/682e187e-ed34-8004-a80a-788f1da6cc0d#52-architecturally-significant-design-packages">5.2 Architecturally Significant Design Packages</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/682e187e-ed34-8004-a80a-788f1da6cc0d#53-pattern">5.3 Pattern</a></p>
</li>
</ul>
</li>
<li>
<p><a href="https://chatgpt.com/c/682e187e-ed34-8004-a80a-788f1da6cc0d#6-process-view">6. Process View</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/682e187e-ed34-8004-a80a-788f1da6cc0d#7-deployment-view">7. Deployment View</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/682e187e-ed34-8004-a80a-788f1da6cc0d#8-implementation-view">8. Implementation View</a></p>
<ul>
<li>
<p><a href="https://chatgpt.com/c/682e187e-ed34-8004-a80a-788f1da6cc0d#81-overview">8.1 Overview</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/682e187e-ed34-8004-a80a-788f1da6cc0d#82-layers">8.2 Layers</a></p>
</li>
</ul>
</li>
<li>
<p><a href="https://chatgpt.com/c/682e187e-ed34-8004-a80a-788f1da6cc0d#9-data-view">9. Data View</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/682e187e-ed34-8004-a80a-788f1da6cc0d#10-size-and-performance">10. Size and Performance</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/682e187e-ed34-8004-a80a-788f1da6cc0d#11-quality">11. Quality</a></p>
</li>
</ul>
<h2>1. Introduction</h2>
<h3>1.1 Purpose</h3>
<p>This document outlines the software architecture of the "Gamified-Programming" application, focusing on the design decisions and components used to structure the system.</p>
<h3>1.2 Scope</h3>
<p>This architecture supports a gamified Python learning platform where users can interact with lessons and quizzes in a game-like environment. It includes components for frontend interaction, backend logic, game logic, authentication, and content management.</p>
<h3>1.3 Definitions, Acronyms and Abbreviations</h3>

Abbreviation | Explanation
-- | --
MVC | Model-View-Controller
CRUD | Create, Read, Update, Delete
JSX/TSX | JavaScript/TypeScript XML


<h3>1.4 References</h3>
<p>N/A</p>
<h3>1.5 Overview</h3>
<p>The system architecture adheres to the MVC pattern using React, Node.js/Express.js, SQLite, Firebase, and Python for backend logic and game rules.</p>
<h2>2. Architectural Representation</h2>
<p>Architecture follows the MVC model:</p>
<ul>
<li>
<p><strong>Model</strong>: Manages data (SQLite, Firebase)</p>
</li>
<li>
<p><strong>View</strong>: Frontend components using React, JSX/TSX</p>
</li>
<li>
<p><strong>Controller</strong>: Express.js API routes, Python game logic</p>
</li>
</ul>
<h2>3. Architectural Goals and Constraints</h2>
<h3>Goals:</h3>
<ul>
<li>
<p>Clear separation of concerns (MVC)</p>
</li>
<li>
<p>Scalable, modular design for future features</p>
</li>
<li>
<p>Real-time feedback for interactive user experience</p>
</li>
<li>
<p>Easy maintainability and customizability</p>
</li>
</ul>
<h3>Constraints:</h3>
<ul>
<li>
<p>Multilingual frontend (JSX, TSX) and backend (Node.js, Python)</p>
</li>
<li>
<p>Limited initial features in CRUD implementation</p>
</li>
<li>
<p>Integration between Firebase Authentication and Express.js</p>
</li>
</ul>
<h2>4. Use-Case View</h2>
<p>Users can:</p>
<ul>
<li>
<p>Register and log in (Firebase Auth)</p>
</li>
<li>
<p>Navigate lessons and quizzes</p>
</li>
<li>
<p>Submit answers and receive instant feedback</p>
</li>
<li>
<p>View learning progress (planned)</p>
</li>
</ul>
<h3>4.1 Use-Case Realizations</h3>
<p>Actors:</p>
<ul>
<li>
<p><strong>User</strong>: Registers, logs in, plays quizzes, views lessons</p>
</li>
<li>
<p><strong>Admin/Developer</strong>: Adds new lessons/quizzes via JSON</p>
</li>
</ul>
<h2>5. Logical View</h2>
<h3>5.1 Overview</h3>
<p>The application is split into three logical parts:</p>
<ul>
<li>
<p><strong>Frontend</strong> (React + TailwindCSS): Presentation logic</p>
</li>
<li>
<p><strong>Backend</strong> (Express.js + Firebase + SQLite): API and business logic</p>
</li>
<li>
<p><strong>Game Logic</strong> (Python): Rules for lesson interaction and quiz checking</p>
</li>
</ul>
<h3>5.2 Architecturally Significant Design Packages</h3>
<ul>
<li>
<p>React Components: UI/UX</p>
</li>
<li>
<p>Express Routes: API endpoints</p>
</li>
<li>
<p>Firebase SDK: Auth &amp; Data</p>
</li>
<li>
<p>SQLite: Local data storage</p>
</li>
<li>
<p>JSON files: Quiz and lesson content</p>
</li>
</ul>
<h3>5.3 Pattern</h3>
<p>The MVC pattern is used to keep data logic, UI, and control flow separate and maintainable.</p>
<h2>6. Process View</h2>
<p>User interactions trigger React events -&gt; calls to backend APIs -&gt; database/game logic processes -&gt; UI updates with new state or feedback.</p>
<h2>7. Deployment View</h2>
<ul>
<li>
<p>Deployed locally or via cloud (e.g., Firebase Hosting or Vercel for frontend, Node.js backend on Heroku/Render)</p>
</li>
<li>
<p>Lightweight SQLite backend</p>
</li>
<li>
<p>Python logic runs as a callable module</p>
</li>
</ul>
<h2>8. Implementation View</h2>
<h3>8.1 Overview</h3>
<p>Project divided into React frontend, Express backend, Python game engine</p>
<h3>8.2 Layers</h3>
<ul>
<li>
<p><strong>Presentation Layer</strong>: React components, Tailwind styling</p>
</li>
<li>
<p><strong>Business Logic Layer</strong>: Node.js API, Python quiz evaluation</p>
</li>
<li>
<p><strong>Data Layer</strong>: Firebase (auth), SQLite (storage), JSON (content)</p>
</li>
</ul>
<h2>9. Data View</h2>
<ul>
<li>
<p><strong>Create</strong>: User registration, quiz/lesson creation via JSON</p>
</li>
<li>
<p><strong>Read</strong>: Display of courses, quizzes</p>
</li>
<li>
<p><strong>Update</strong>: Real-time UI feedback</p>
</li>
<li>
<p><strong>Delete</strong>: Planned for user progress deletion</p>
</li>
</ul>
<h2>10. Size and Performance</h2>
<ul>
<li>
<p>Optimized React rendering with virtual DOM</p>
</li>
<li>
<p>Tailwind keeps CSS lightweight</p>
</li>
<li>
<p>Backend designed for low-latency API responses</p>
</li>
<li>
<p>Firebase ensures quick authentication</p>
</li>
</ul>
<h2>11. Quality</h2>
<ul>
<li>
<p>High modularity with reusable components</p>
</li>
<li>
<p>Scalable design allows future feature expansion</p>
</li>
<li>
<p>Clear folder structure</p>
</li>
<li>
<p>Real-time feedback improves user experience</p>
</li>
<li>
<p>Responsive design across screen sizes</p>
</li>
</ul>
<hr>
<p><strong>Team:</strong> Gamified-Programming<br>
<strong>Architecture:</strong> MVC<br>
<strong>Frontend Tech:</strong> TSX, JSX, Python, TailwindCSS<br>
<strong>Backend Tech:</strong> Node.js, Express.js, Firebase, SQLite<br>
<strong>Game Logic:</strong> Python modules with JSON input<br>
<strong>Routing:</strong> React Router<br>
<strong>Authentication:</strong> Firebase</p></body></html><!--EndFragment-->
</body>
</html># Software Architecture Document

# Table of Contents

* [[1. Introduction](https://chatgpt.com/c/682e187e-ed34-8004-a80a-788f1da6cc0d#1-introduction)](#1-introduction)

  * [[1.1 Purpose](https://chatgpt.com/c/682e187e-ed34-8004-a80a-788f1da6cc0d#11-purpose)](#11-purpose)
  * [[1.2 Scope](https://chatgpt.com/c/682e187e-ed34-8004-a80a-788f1da6cc0d#12-scope)](#12-scope)
  * [[1.3 Definitions, Acronyms and Abbreviations](https://chatgpt.com/c/682e187e-ed34-8004-a80a-788f1da6cc0d#13-definitions-acronyms-and-abbreviations)](#13-definitions-acronyms-and-abbreviations)
  * [[1.4 References](https://chatgpt.com/c/682e187e-ed34-8004-a80a-788f1da6cc0d#14-references)](#14-references)
  * [[1.5 Overview](https://chatgpt.com/c/682e187e-ed34-8004-a80a-788f1da6cc0d#15-overview)](#15-overview)
* [[2. Architectural Representation](https://chatgpt.com/c/682e187e-ed34-8004-a80a-788f1da6cc0d#2-architectural-representation)](#2-architectural-representation)
* [[3. Architectural Goals and Constraints](https://chatgpt.com/c/682e187e-ed34-8004-a80a-788f1da6cc0d#3-architectural-goals-and-constraints)](#3-architectural-goals-and-constraints)
* [[4. Use-Case View](https://chatgpt.com/c/682e187e-ed34-8004-a80a-788f1da6cc0d#4-use-case-view)](#4-use-case-view)

  * [[4.1 Use-Case Realizations](https://chatgpt.com/c/682e187e-ed34-8004-a80a-788f1da6cc0d#41-use-case-realizations)](#41-use-case-realizations)
* [[5. Logical View](https://chatgpt.com/c/682e187e-ed34-8004-a80a-788f1da6cc0d#5-logical-view)](#5-logical-view)

  * [[5.1 Overview](https://chatgpt.com/c/682e187e-ed34-8004-a80a-788f1da6cc0d#51-overview)](#51-overview)
  * [[5.2 Architecturally Significant Design Packages](https://chatgpt.com/c/682e187e-ed34-8004-a80a-788f1da6cc0d#52-architecturally-significant-design-packages)](#52-architecturally-significant-design-packages)
  * [[5.3 Pattern](https://chatgpt.com/c/682e187e-ed34-8004-a80a-788f1da6cc0d#53-pattern)](#53-pattern)
* [[6. Process View](https://chatgpt.com/c/682e187e-ed34-8004-a80a-788f1da6cc0d#6-process-view)](#6-process-view)
* [[7. Deployment View](https://chatgpt.com/c/682e187e-ed34-8004-a80a-788f1da6cc0d#7-deployment-view)](#7-deployment-view)
* [[8. Implementation View](https://chatgpt.com/c/682e187e-ed34-8004-a80a-788f1da6cc0d#8-implementation-view)](#8-implementation-view)

  * [[8.1 Overview](https://chatgpt.com/c/682e187e-ed34-8004-a80a-788f1da6cc0d#81-overview)](#81-overview)
  * [[8.2 Layers](https://chatgpt.com/c/682e187e-ed34-8004-a80a-788f1da6cc0d#82-layers)](#82-layers)
* [[9. Data View](https://chatgpt.com/c/682e187e-ed34-8004-a80a-788f1da6cc0d#9-data-view)](#9-data-view)
* [[10. Size and Performance](https://chatgpt.com/c/682e187e-ed34-8004-a80a-788f1da6cc0d#10-size-and-performance)](#10-size-and-performance)
* [[11. Quality](https://chatgpt.com/c/682e187e-ed34-8004-a80a-788f1da6cc0d#11-quality)](#11-quality)

## 1. Introduction

### 1.1 Purpose

This document outlines the software architecture of the "Gamified-Programming" application, focusing on the design decisions and components used to structure the system.

### 1.2 Scope

This architecture supports a gamified Python learning platform where users can interact with lessons and quizzes in a game-like environment. It includes components for frontend interaction, backend logic, game logic, authentication, and content management.

### 1.3 Definitions, Acronyms and Abbreviations

| Abbreviation | Explanation                  |
| ------------ | ---------------------------- |
| MVC          | Model-View-Controller        |
| CRUD         | Create, Read, Update, Delete |
| JSX/TSX      | JavaScript/TypeScript XML    |

### 1.4 References

N/A

### 1.5 Overview

The system architecture adheres to the MVC pattern using React, Node.js/Express.js, SQLite, Firebase, and Python for backend logic and game rules.

## 2. Architectural Representation

Architecture follows the MVC model:

* **Model**: Manages data (SQLite, Firebase)
* **View**: Frontend components using React, JSX/TSX
* **Controller**: Express.js API routes, Python game logic

## 3. Architectural Goals and Constraints

### Goals:

* Clear separation of concerns (MVC)
* Scalable, modular design for future features
* Real-time feedback for interactive user experience
* Easy maintainability and customizability

### Constraints:

* Multilingual frontend (JSX, TSX) and backend (Node.js, Python)
* Limited initial features in CRUD implementation
* Integration between Firebase Authentication and Express.js

## 4. Use-Case View

Users can:

* Register and log in (Firebase Auth)
* Navigate lessons and quizzes
* Submit answers and receive instant feedback
* View learning progress (planned)

### 4.1 Use-Case Realizations

Actors:

* **User**: Registers, logs in, plays quizzes, views lessons
* **Admin/Developer**: Adds new lessons/quizzes via JSON

## 5. Logical View

### 5.1 Overview

The application is split into three logical parts:

* **Frontend** (React + TailwindCSS): Presentation logic
* **Backend** (Express.js + Firebase + SQLite): API and business logic
* **Game Logic** (Python): Rules for lesson interaction and quiz checking

### 5.2 Architecturally Significant Design Packages

* React Components: UI/UX
* Express Routes: API endpoints
* Firebase SDK: Auth & Data
* SQLite: Local data storage
* JSON files: Quiz and lesson content

### 5.3 Pattern

The MVC pattern is used to keep data logic, UI, and control flow separate and maintainable.

## 6. Process View

User interactions trigger React events -> calls to backend APIs -> database/game logic processes -> UI updates with new state or feedback.

## 7. Deployment View

* Deployed locally or via cloud (e.g., Firebase Hosting or Vercel for frontend, Node.js backend on Heroku/Render)
* Lightweight SQLite backend
* Python logic runs as a callable module

## 8. Implementation View

### 8.1 Overview

Project divided into React frontend, Express backend, Python game engine

### 8.2 Layers

* **Presentation Layer**: React components, Tailwind styling
* **Business Logic Layer**: Node.js API, Python quiz evaluation
* **Data Layer**: Firebase (auth), SQLite (storage), JSON (content)

## 9. Data View

* **Create**: User registration, quiz/lesson creation via JSON
* **Read**: Display of courses, quizzes
* **Update**: Real-time UI feedback
* **Delete**: Planned for user progress deletion

## 10. Size and Performance

* Optimized React rendering with virtual DOM
* Tailwind keeps CSS lightweight
* Backend designed for low-latency API responses
* Firebase ensures quick authentication

## 11. Quality

* High modularity with reusable components
* Scalable design allows future feature expansion
* Clear folder structure
* Real-time feedback improves user experience
* Responsive design across screen sizes

---

**Team:** Gamified-Programming
**Architecture:** MVC
**Frontend Tech:** TSX, JSX, Python, TailwindCSS
**Backend Tech:** Node.js, Express.js, Firebase, SQLite
**Game Logic:** Python modules with JSON input
**Routing:** React Router
**Authentication:** Firebase