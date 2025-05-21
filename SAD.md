<h1>Software Architecture Document</h1>

<h2>Table of Contents</h2>
<p><a href="#1-introduction">1. Introduction</a></p>
<p><a href="#11-purpose">1.1 Purpose</a></p>
<p><a href="#12-scope">1.2 Scope</a></p>
<p><a href="#13-definitions-acronyms-and-abbreviations">1.3 Definitions, Acronyms and Abbreviations</a></p>
<p><a href="#14-references">1.4 References</a></p>
<p><a href="#15-overview">1.5 Overview</a></p>
<p><a href="#2-architectural-representation">2. Architectural Representation</a></p>
<p><a href="#3-architectural-goals-and-constraints">3. Architectural Goals and Constraints</a></p>
<p><a href="#4-use-case-view">4. Use-Case View</a></p>
<p><a href="#41-use-case-realizations">4.1 Use-Case Realizations</a></p>
<p><a href="#5-logical-view">5. Logical View</a></p>
<p><a href="#51-overview">5.1 Overview</a></p>
<p><a href="#52-architecturally-significant-design-packages">5.2 Architecturally Significant Design Packages</a></p>
<p><a href="#53-pattern">5.3 Pattern</a></p>
<p><a href="#6-process-view">6. Process View</a></p>
<p><a href="#7-deployment-view">7. Deployment View</a></p>
<p><a href="#8-implementation-view">8. Implementation View</a></p>
<p><a href="#81-overview">8.1 Overview</a></p>
<p><a href="#82-layers">8.2 Layers</a></p>
<p><a href="#9-data-view">9. Data View</a></p>
<p><a href="#10-size-and-performance">10. Size and Performance</a></p>
<p><a href="#11-quality">11. Quality</a></p>

<h2 id="1-introduction">1. Introduction</h2>

<h3 id="11-purpose">1.1 Purpose</h3>
<p>This document outlines the software architecture of the "Gamified-Programming" application, focusing on the design decisions and components used to structure the system.</p>

<h3 id="12-scope">1.2 Scope</h3>
<p>This architecture supports a gamified Python learning platform where users interact with lessons and quizzes in a game-like environment. It includes components for frontend interaction, backend logic, game logic, authentication, and content management.</p>

<h3 id="13-definitions-acronyms-and-abbreviations">1.3 Definitions, Acronyms and Abbreviations</h3>
<ul>
  <li><strong>MVC:</strong> Model-View-Controller</li>
  <li><strong>CRUD:</strong> Create, Read, Update, Delete</li>
  <li><strong>JSX/TSX:</strong> JavaScript/TypeScript XML</li>
</ul>

<h3 id="14-references">1.4 References</h3>
<p>N/A</p>

<h3 id="15-overview">1.5 Overview</h3>
<p>The system architecture adheres to the MVC pattern using React for the frontend, Node.js/Express.js for backend APIs, Supabase for cloud database and authentication, and Python for game logic and quiz evaluation.</p>

<h2 id="2-architectural-representation">2. Architectural Representation</h2>
<p>Architecture follows the MVC model:</p>
<ul>
  <li><strong>Model:</strong> Supabase (PostgreSQL) for user data, quiz progress, and content</li>
  <li><strong>View:</strong> React frontend components using JSX/TSX</li>
  <li><strong>Controller:</strong> Flask/Express API routes, invoking Python game logic modules</li>
</ul>

<h2 id="3-architectural-goals-and-constraints">3. Architectural Goals and Constraints</h2>

<h4>Goals:</h4>
<ul>
  <li>Clear separation of concerns using MVC</li>
  <li>Modular and scalable codebase</li>
  <li>Real-time feedback for interactive experience</li>
  <li>Easy maintainability and customizability</li>
  <li>Integration with Supabase for scalable backend and auth</li>
</ul>

<h4>Constraints:</h4>
<ul>
  <li>Frontend and backend use mixed languages (TSX, Node.js, Python)</li>
  <li>Initial implementation limited in CRUD scope</li>
  <li>Python logic integration requires coordination with Flask API</li>
</ul>

<h2 id="4-use-case-view">4. Use-Case View</h2>
<p>Users can:</p>
<ul>
  <li>Register and log in (via Supabase Auth)</li>
  <li>Browse and take lessons or quizzes</li>
  <li>Submit answers and receive instant feedback</li>
  <li>Track their learning progress (via Supabase DB)</li>
</ul>

<h3 id="41-use-case-realizations">4.1 Use-Case Realizations</h3>
<ul>
  <li><strong>User:</strong> Registers, logs in, attempts quizzes, reads lessons</li>
  <li><strong>Admin/Developer:</strong> Uploads lesson/quiz content using JSON files</li>
</ul>

<h2 id="5-logical-view">5. Logical View</h2>

<h3 id="51-overview">5.1 Overview</h3>
<p>The application is divided into:</p>
<ul>
  <li><strong>Frontend:</strong> Built with React and TailwindCSS for UI</li>
  <li><strong>Backend:</strong> Flask server acting as API layer, connected to Supabase</li>
  <li><strong>Game Logic:</strong> Modular Python scripts handle content loading, task processing, and quiz validation</li>
</ul>

<h3 id="52-architecturally-significant-design-packages">5.2 Architecturally Significant Design Packages</h3>
<ul>
  <li>React Components: Interface and navigation</li>
  <li>Flask Routes: API entry points for user interaction</li>
  <li>Supabase SDK: User authentication and data persistence</li>
  <li>Python Modules: Quiz evaluation and content parsing</li>
  <li>JSON Files: Define lessons and quiz tasks</li>
</ul>

<h3 id="53-pattern">5.3 Pattern</h3>
<p>The MVC pattern separates UI, business logic, and data handling. This ensures a maintainable and flexible architecture.</p>

<h2 id="6-process-view">6. Process View</h2>
<p>User actions in the frontend trigger events → API requests sent to Flask → Python logic processes content → Supabase stores/returns data → frontend updates state and renders feedback.</p>

<h2 id="7-deployment-view">7. Deployment View</h2>
<ul>
  <li><strong>Frontend:</strong> Deployed via Vercel or Firebase Hosting</li>
  <li><strong>Backend:</strong> Flask server hosted on Render or Heroku</li>
  <li><strong>Database & Auth:</strong> Supabase cloud platform</li>
  <li><strong>Python Game Logic:</strong> Packaged as callable module under `/game_logic`</li>
</ul>

<h2 id="8-implementation-view">8. Implementation View</h2>

<h3 id="81-overview">8.1 Overview</h3>
<p>The project is organized into separate folders for the React frontend, Flask API backend, and Python game logic engine. Communication is done via REST APIs.</p>

<h3 id="82-layers">8.2 Layers</h3>
<ul>
  <li><strong>Presentation Layer:</strong> React + TailwindCSS for styling and interactivity</li>
  <li><strong>Business Logic Layer:</strong> Flask APIs with Python modules for quiz validation</li>
  <li><strong>Data Layer:</strong> Supabase (PostgreSQL), Supabase Auth, and local JSON content</li>
</ul>

<h2 id="9-data-view">9. Data View</h2>
<ul>
  <li><strong>Create:</strong> User registration, quiz results, and task progress via Supabase</li>
  <li><strong>Read:</strong> Load user data, quizzes, and lesson content</li>
  <li><strong>Update:</strong> Track quiz answers using Supabase RPC (`upsert_quiz_progress`)</li>
  <li><strong>Delete:</strong> Future implementation for user data reset</li>
</ul>

<h2 id="10-size-and-performance">10. Size and Performance</h2>
<ul>
  <li>Efficient rendering using React Virtual DOM</li>
  <li>Lightweight UI with TailwindCSS</li>
  <li>Supabase provides optimized cloud-hosted database performance</li>
  <li>Minimal server latency for real-time quiz feedback</li>
</ul>

<h2 id="11-quality">11. Quality</h2>
<ul>
  <li>Modular design using Python classes and React components</li>
  <li>Real-time feedback enhances user engagement</li>
  <li>Supabase supports scalable storage and secure authentication</li>
  <li>Codebase is structured for future extensibility and easy onboarding</li>
  <li>Fully responsive UI for mobile and desktop usage</li>
</ul>
