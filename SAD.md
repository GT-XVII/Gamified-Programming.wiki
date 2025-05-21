<h1>Software Architecture Document</h1>

<h2>1. Introduction</h2>

<h3>1.1 Purpose</h3>
<p>This Software Architecture Document (SAD) outlines the technical foundation of the "Gamified-Programming" project. It defines the architecture, key components, design principles, technology stack, and database integration strategy.</p>

<h3>1.2 Scope</h3>
<p>The project is a gamified learning platform designed to teach fundamental Python programming concepts using interactive quizzes and coding challenges. It supports real-time feedback, user tracking, and modular lesson content delivered from JSON files.</p>

<h3>1.3 Definitions, Acronyms, and Abbreviations</h3>
<ul>
  <li><strong>MVC:</strong> Model-View-Controller</li>
  <li><strong>SRS:</strong> Software Requirements Specification</li>
  <li><strong>TSX/JSX:</strong> TypeScript/JavaScript XML</li>
  <li><strong>RPC:</strong> Remote Procedure Call</li>
</ul>

<h3>1.4 References</h3>
<ul>
  <li>n/a</li>
</ul>

<h3>1.5 Overview</h3>
<p>This document outlines architectural design, logical layers, component interactions, database use, performance, constraints, and quality standards. It also complements the Software Requirements Specification (SRS) hosted on the project's wiki.</p>

<h2 id="2-architecture">2. Architectural Representation</h2>
<ul>
  <li><strong>Model:</strong> Supabase PostgreSQL for user data, quiz results, and progress.</li>
  <li><strong>View:</strong> React (JSX/TSX) + TailwindCSS UI components.</li>
  <li><strong>Controller:</strong> Flask APIs that coordinate between Python quiz logic and Supabase.</li>
</ul>

<h2 id="3-goals">3. Architectural Goals and Constraints</h2>

<h3>Goals</h3>
<ul>
  <li>Modular code using MVC.</li>
  <li>Real-time user feedback and progress tracking.</li>
  <li>Simple, maintainable design that scales with content and users.</li>
</ul>

<h3>Constraints</h3>
<ul>
  <li>Multi-language stack: Python, TypeScript, Node.js.</li>
  <li>Frontend uses htmx and HTML5 for partial reloads.</li>
  <li>Backend must coordinate Flask, Express.js, and Supabase RPCs.</li>
</ul>

<h2 id="4-usecases">4. Use-Case View</h2>
<p>See Use Case Diagram in the SRS</p>
<ul>
  <li>User registers/logs in via Supabase.</li>
  <li>User loads lessons, submits answers, and receives feedback.</li>
  <li>Admin uploads JSON quiz content.</li>
</ul>

<h2 id="5-logical">5. Logical View</h2>

<h3>5.1 Overview</h3>
<ul>
  <li><strong>Frontend:</strong> React, htmx, and TailwindCSS</li>
  <li><strong>Backend:</strong> Flask API for Python logic, Express.js endpoints</li>
  <li><strong>Database:</strong> Supabase for user data, progress, quiz results</li>
</ul>

<h3>5.2 Key Packages</h3>
<ul>
  <li><code>game_logic/</code> – Python modules (`loader.py`, `quiz_logic.py`, etc.)</li>
  <li><code>users</code> – Supabase table (firebase_uid, email, username)</li>
  <li><code>quiz_progress</code> – Stores score, task_id, user_id, and timestamps</li>
</ul>

<h2 id="6-process">6. Process View</h2>
<p>React or htmx triggers API call → Flask handles validation → Python evaluates input → Supabase stores result → frontend shows feedback.</p>

<h2 id="7-deployment">7. Deployment View</h2>
<ul>
  <li><strong>Frontend:</strong> currently local or in-progress </li>
  <li><strong>Backend:</strong>  currently local or in-progress </li>
  <li><strong>Database:</strong> Supabase PostgreSQL</li>
</ul>

<h2 id="8-implementation">8. Implementation View</h2>

<h3>8.1 Overview</h3>
<p>Modular file structure: `/src` for React, `/backend` for Python + Supabase code, `/game_logic` for core logic, `/tests` for unit testing.</p>

<h3>8.2 Layers</h3>
<ul>
  <li><strong>Presentation:</strong> React (TSX), htmx, HTML5</li>
  <li><strong>Logic:</strong> Flask APIs and Python quiz validator</li>
  <li><strong>Data:</strong> Supabase tables (users, quiz_progress), JSON content files</li>
</ul>

<h2 id="9-data">9. Data View</h2>
<ul>
  <li><strong>Tables:</strong> `users`, `quiz_progress`</li>
  <li><strong>Upserts:</strong> Quiz data saved via `upsert_quiz_progress` RPC</li>
  <li><strong>Data Backup:</strong> Supabase manages backups; data is saved in real-time</li>
</ul>

<h2 id="10-performance">10. Size and Performance</h2>
<ul>
  <li>Lightweight styling using TailwindCSS</li>
  <li>Fast, indexed Supabase queries</li>
</ul>

<h2 id="11-quality">11. Quality</h2>
<ul>
  <li>Clean Code Standards (PEP8, ESLint)</li>
  <li>Version Control: Git + GitHub branching, and code reviews</li>
  <li>Cross-browser compatible and mobile-friendly</li>
</ul>

<h2 id="12-documentation">12. Documentation and Help</h2>
<ul>
  <li><strong>Wiki:</strong> Version-controlled documentation and SRS updates</li>
</ul>

<h2 id="13-interfaces">13. Interfaces</h2>
<ul>
  <li><strong>Quiz Interface:</strong> Input field, submit button, feedback area</li>
  <li><strong>Dashboard:</strong> Tracks user progress across lessons</li>
</ul>

<h2 id="14-standards">14. Standards</h2>
<ul>
  <li>Python: PEP8</li>
  <li>JavaScript/TypeScript: ESLint + Prettier</li>
</ul>

<h2 id="15-supportability">15. Supportability</h2>
<ul>
  <li>Follow clean code </li>
  <li>Isolated Python logic for easy testing and maintenance</li>
</ul>
