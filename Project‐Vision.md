# Project Vision  : Interactive Python Game 

## Objective : 

* teach basic Python programming concepts such as booleans 
* teach interactively using explanations, examples, and quizzes

## Function : 

users learn learn Python through :
* Explaining Python topics with explanations and examples.
* interactive quizzes and coding challenges.
* Providing instant feedback based on user input and comparisons with predefined correct solutions stored in JSON files.
* Helping users understand mistakes through detailed explanations.

## Key Subsystems :

* Content Loader : Loads and parses JSON files for each topic
* Content Processor : Categorize and iterate over elements of JSON files 
* Input Collector : Gathers player inputs from the quizzes and coding tasks
* Solution Validator : Compares player answers with stored solutions
* Feedback Generator : Provides feedback based on player responses, showing correct answers or explanations if necessary.

## Dependencies : 

* JSON Files for contents and quizzes (which we already have in a structured and valid manner) 
* External Libraries such as to process JSON files 
* UI/UX that renders content dynamically and collects user input 

