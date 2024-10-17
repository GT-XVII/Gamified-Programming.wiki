# Use Case 1: Completing a  Quiz

## 1. Brief Description
This use case describes the process in which the user completes a quiz on a Python topic. The user interacts with the quiz system by answering multiple-choice or fill-in-the-blank questions and submitting their answers. 
After submitting each answer, the system instantly provides feedback by showing whether the answer is correct or incorrect, along with the correct solution (if wrong). After the quiz is completed, the user is shown an overall score based on their performance.

## 2. Actors
- **Primary Actor**: User (interacts with the quiz interface).
- **Supporting Actor**: System (loads the quiz questions, processes the answers, provides feedback, and saves progress).

## 3. Preconditions
1. The user has logged into the system.
2. The user has opened a topic.
3. user has looked through topic content.
3. The quiz for the topic is being displayed.

## 4. Postconditions
1. The user's score are saved in the system.
2. The user can revisit the quiz and view results afterwards.

## 5. Main Flow
1. **The user selects a Python topic.**  
   The topic content is shown, and the user is provided with a "Start Quiz" button at the end of the content.
2. **The user chosses "Start Quiz."**  
   The system loads the quiz page
3. **The user answers the first question.**  
   The user inputs their answer to the first question.
4. **The user submits the answer.**  
   The user clicks the "Submit" button to submit the answer for the current question.
5. **The system provides instant feedback.**  
   - If the answer is correct, the system displays "Correct."
   - If the answer is incorrect, the system displays "Incorrect" and shows the correct answer.
   - The system also tracks whether the user answered correctly.
6. **The user answers the next question.**  
   Steps 3–5 are repeated for each remaining question in the quiz.
7. **The user submits the final question.**  
   Once the user submits the answer to the last question, the system processes the entire quiz.
8. **The system shows the overall score.**  
   - The system calculates the total number of correct answers.
   - The system displays an overall score.
   - The system allows the user to review each question including feedback.
9. **The user's progress is saved.**  
   The system saves the quiz score and feedback, allowing the user to review it later.

## 7. Alternative Flows
- **Alternative Flow 1: User cancels the quiz.**
 1. At any point during the quiz, the user can cancel.
 2. The system asks the user to confirm
 3. If confirmed, the quiz is canceled, and no data is saved. The user is returned to the topic page 

- **Alternative Flow 2: System error occurs.**
  1. If the system encounters an error while processing the quiz (e.g., loss of network connection), the user is shown an error message.
  2. The user may retry submission or exit the quiz.

## 8. Special Requirements
1. **Real-time feedback**: The system should provide instant feedback after each question is submitted.
2. **Overall score**: After the quiz is completed, the system must display the total score.

## 9. Assumptions
1. Users have a basic understanding of the quiz interface 
2. The quiz is correctly created and contains functioning JSON data 

## 11. Activity Diagram
![ActivityDiagramQuiz drawio (1)](https://github.com/user-attachments/assets/d47fd1cd-a982-4dea-bc11-560017dbc43c)

## 12. Mockup
Course Description
![image](https://github.com/user-attachments/assets/34e72f76-4852-4f0e-a020-9b4b2a6e7504)

Question and input field
![image](https://github.com/user-attachments/assets/e8b47674-9dae-4b16-a06d-70ee519d320c)

Answer verification field
![image](https://github.com/user-attachments/assets/df88c5ae-3aff-4882-8910-7980d31417b7)








   