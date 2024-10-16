# Use Case 2: Viewing Progress Dashboard

## 1. Brief Description
This use case describes how the user can view their progress in the Game. 
The dashboard displays information such as  completed lessons, and overall performance metrics, allowing the user to track their learning journey. 

## 2. Actors
- **Primary Actor:** User (views their progress on the dashboard).
- **Supporting Actor:** System (retrieves and displays progress data from the database).

## 3. Preconditions
- The user is logged into the system.
- The user has completed at least one quiz.

## 4. Postconditions
- The user's progress data is displayed.

## 5. Main Flow
1. The user logs into the system and navigates to the progress dashboard.
2. The system retrieves the user's progress data from the database.
3. The dashboard displays:
   - Completed topics and quizzes.
   - Scores for each quiz.
   - average score
   - total quizzes completed.
4. The user selects a completed quiz to review feedback.
5. The system displays the correct answers and feedback on incorrect responses
6. The user navigates back to the main progress dashboard.
7. The user can continue reviewing the dashboard or exit it .

## 6. Alternative Flows

### Alternative Flow 1: No Progress Available
1. If the user has not completed any quizzes, the system displays a message that no progress is available and they should do a quiz 

### Alternative Flow 2: System Error
1. If a system error occurs while retrieving progress data, the user is shown an error message.
2. The user can refresh the page or return to the previous screen.

## 7. Special Requirements
- all progress data is updated after each quiz is completed.
- The dashboard must be easily navigable and user-friendly.

## 8. Assumptions
- The user has successfully completed quizzes, and the system has saved their progress.
- The database contains accurate information on the user performance.

## 9. Mockup
![image](https://github.com/user-attachments/assets/29b47a2c-5f7c-4a9e-893a-9cc3dc9367d6)

## 10. Activity Diagram 
![Use Case 2 Diagram](https://github.com/GT-XVII/Gamified-Programming/blob/07b665d1ff06fd99332bf1f1477a798153ea20da/usecase2vers2.drawio.png)

Swim Vi
![ActivityDiagramProgress drawio](https://github.com/user-attachments/assets/fa88da4c-fb60-4324-b551-c887bccc29e0)
ew

## 11. Feature File
![ActivityDiagramProgress drawio](https://github.com/user-attachments/assets/116e3f03-cb5d-4e51-885a-7d294beef93b)

[Feature: View Progress Dashboard](https://github.com/GT-XVII/Gamified-Programming/blob/9d5ac5861ed0c93e8e6730d413a8898d7cc1e0f3/features/view_progress_dashboard.feature)

