<h1>Software Architecture Document</h1>

<h2>Table of Contents</h2>
<p><a href="#1-introduction">1. Introduction</a></p>
<p><a href="#11-purpose">1.1 Purpose</a></p>
<p><a href="#12-scope">1.2 Scope</a></p>
<p><a href="#13-definitions">1.3 Definitions, Acronyms and Abbreviations</a></p>
<p><a href="#14-references">1.4 References</a></p>
<p><a href="#15-overview">1.5 Overview</a></p>
<p><a href="#2-architecture">2. Architectural Representation</a></p>
<p><a href="#3-goals">3. Architectural Goals and Constraints</a></p>
<p><a href="#4-usecases">4. Use-Case View</a></p>
<p><a href="#41-realizations">4.1 Use-Case Realizations</a></p>
<p><a href="#5-logical">5. Logical View</a></p>
<p><a href="#51-logical-overview">5.1 Overview</a></p>
<p><a href="#52-packages">5.2 Architecturally Significant Design Packages</a></p>
<p><a href="#53-pattern">5.3 Pattern</a></p>
<p><a href="#6-process">6. Process View</a></p>
<p><a href="#7-deployment">7. Deployment View</a></p>
<p><a href="#8-implementation">8. Implementation View</a></p>
<p><a href="#81-implementation-overview">8.1 Overview</a></p>
<p><a href="#82-layers">8.2 Layers</a></p>
<p><a href="#9-data">9. Data View</a></p>
<p><a href="#10-performance">10. Size and Performance</a></p>
<p><a href="#11-quality">11. Quality</a></p>

<h2 id="1-introduction">1. Introduction</h2>

<h3 id="11-purpose">1.1 Purpose</h3>
<p>This document defines the software architecture for the "Gamified-Programming" web application. It outlines the design principles, key technologies, and architectural patterns used.</p>

<h3 id="12-scope">1.2 Scope</h3>
<p>The application is a gamified learning platform where users complete Python-based lessons and quizzes. The system includes frontend interactions, backend logic, a game engine, and a Supabase-powered database for authentication and progress tracking.</p>

<h3 id="13-definitions">1.3 Definitions, Acronyms and Abbreviations</h3>
<ul>
  <li><strong>MVC:</strong> Model-View-Controller</li>
  <li><strong>CRUD:</strong> Create, Read, Update, Delete</li>
  <li><strong>JSX/TSX:</strong> JavaScript/TypeScript XML</li>
</ul>

<h3 id="14-references">1.4 References</h3>
<p>Not applicable.</p>

<h3 id="15-overview">1.5 Overview</h3>
<p>The system is implemented using React, Flask, Supabase (PostgreSQL), and Python modules. It follows the MVC pattern and emphasizes modularity, interactivity, and real-time feedback.</p>

<h2 id="2-architecture">2. Architectural Representation</h2>
<ul>
  <li><strong>Model:</strong> Supabase PostgreSQL tables and RPC functions</li>
  <li><strong>View:</strong> React frontend with TailwindCSS</li>
  <li><strong>Controller:</strong> Flask APIs that trigger Python game logic and Supabase interactions</li>
</ul>

<h2 id="3-goals">3. Architectural Goals and Constraints</h2>

<h4>Goals:</h4>
<ul>
  <li>Use Supabase for secure and scalable data management</li>
  <li>Isolate game logic in Python modules</li>
  <li>Follow modular MVC architecture</li>
  <li>Enable real-time progress feedback</li>
</ul>

<h4>Constraints:</h4>
<ul>
  <li>Mix of Python, TypeScript, and JavaScript</li>
  <li>API security and role management in Supabase</li>
  <li>RPC-based updates must follow PostgreSQL constraints</li>
</ul>

<h2 id="4-usecases">4. Use-Case View</h2>
<ul>
  <li>User registration/login via Supabase</li>
  <li>Progress through quizzes and lessons</li>
  <li>Receive immediate answer feedback</li>
  <li>Review quiz history and results</li>
</ul>

<h3 id="41-realizations">4.1 Use-Case Realizations</h3>
<ul>
  <li><strong>User:</strong> Authenticates, interacts with content</li>
  <li><strong>Admin:</strong> Adds new lessons via JSON</li>
</ul>

<h2 id="5-logical">5. Logical View</h2>

<h3 id="51-logical-overview">5.1 Overview</h3>
<ul>
  <li>Frontend: React + TailwindCSS</li>
  <li>Backend: Flask REST API</li>
  <li>Database: Supabase (PostgreSQL + Auth)</li>
  <li>Game Logic: Python quiz evaluator + task loader</li>
</ul>

<h3 id="52-packages">5.2 Architecturally Significant Design Packages</h3>
<ul>
  <li><strong>React Components:</strong> Lesson, quiz, dashboard UIs</li>
  <li><strong>Flask Routes:</strong> User, quiz, and lesson APIs</li>
  <li><strong>Supabase Tables:</strong> users, quiz_progress</li>
  <li><strong>Python Modules:</strong> `loader`, `quiz_logic`, `content_work`</li>
</ul>

<h3 id="53-pattern">5.3 Pattern</h3>
<p>The project uses MVC: Python and Flask serve the controller layer, Supabase is the model, and React handles views.</p>

<h2 id="6-process">6. Process View</h2>
<p>User actions → React sends request → Flask handles logic → Python validates quiz → Supabase stores results → React updates UI</p>

<h2 id="7-deployment">7. Deployment View</h2>
<ul>
  <li>Frontend: Hosted on Vercel or Firebase Hosting</li>
  <li>Backend: Flask on Heroku or Render</li>
  <li>Database/Auth: Supabase cloud instance</li>
  <li>Python Modules: Packaged with Flask backend</li>
</ul>

<h2 id="8-implementation">8. Implementation View</h2>

<h3 id="81-implementation-overview">8.1 Overview</h3>
<p>The system is divided into separate frontend, backend, and game logic layers. Flask acts as the communication bridge between the UI and Supabase.</p>

<h3 id="82-layers">8.2 Layers</h3>
<ul>
  <li><strong>Presentation:</strong> React + Tailwind</li>
  <li><strong>Logic:</strong> Flask + Python logic modules</li>
  <li><strong>Data:</strong> Supabase tables (users, quiz_progress), JSON for content</li>
</ul>

<h2 id="9-data">9. Data View</h2>
<p>Supabase PostgreSQL is used to store and manage user and quiz data. Relevant tables:</p>

<ul>
  <li><strong>users</strong> – stores UID, email, and username</li>
  <li><strong>quiz_progress</strong> – tracks task correctness, score, quiz ID, timestamp</li>
</ul>

<p>Key operations:</p>
<ul>
  <li><strong>Create:</strong> Insert new users or progress records</li>
  <li><strong>Read:</strong> Retrieve lesson and result data</li>
  <li><strong>Update:</strong> Use Supabase RPC (`upsert_quiz_progress`) to avoid duplicates</li>
  <li><strong>Delete:</strong> Planned for progress reset</li>
</ul>

<h2 id="10-performance">10. Size and Performance</h2>
<ul>
  <li>Fast rendering with React’s virtual DOM</li>
  <li>Supabase provides low-latency API access</li>
  <li>Python logic separated to avoid frontend blocking</li>
  <li>Tailwind keeps CSS size minimal</li>
</ul>

<h2 id="11-quality">11. Quality</h2>
<ul>
  <li>High modularity of codebase</li>
  <li>Scalable with clear separation of concerns</li>
  <li>Supabase handles auth and database efficiently</li>
  <li>Quiz feedback loop provides interactive UX</li>
  <li>Mobile responsive design</li>
</ul>
