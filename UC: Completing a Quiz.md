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

<!-- draw.io diagram -->
<div class="mxgraph" style="max-width:100%;border:1px solid transparent;" data-mxgraph="{&quot;highlight&quot;:&quot;#0000ff&quot;,&quot;nav&quot;:true,&quot;zoom&quot;:2,&quot;resize&quot;:true,&quot;toolbar&quot;:&quot;zoom layers tags lightbox&quot;,&quot;edit&quot;:&quot;_blank&quot;,&quot;xml&quot;:&quot;&lt;mxfile host=\&quot;app.diagrams.net\&quot; agent=\&quot;Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/605.1.15 (KHTML, like Gecko) Version/17.5 Safari/605.1.15\&quot; version=\&quot;24.7.17\&quot;&gt;
  &lt;diagram name=\&quot;Page-1\&quot; id=\&quot;e7e014a7-5840-1c2e-5031-d8a46d1fe8dd\&quot;&gt;
    &lt;mxGraphModel dx=\&quot;3289\&quot; dy=\&quot;1438\&quot; grid=\&quot;1\&quot; gridSize=\&quot;10\&quot; guides=\&quot;1\&quot; tooltips=\&quot;1\&quot; connect=\&quot;1\&quot; arrows=\&quot;1\&quot; fold=\&quot;1\&quot; page=\&quot;1\&quot; pageScale=\&quot;1\&quot; pageWidth=\&quot;1169\&quot; pageHeight=\&quot;826\&quot; background=\&quot;none\&quot; math=\&quot;0\&quot; shadow=\&quot;0\&quot;&gt;
      &lt;root&gt;
        &lt;mxCell id=\&quot;0\&quot; /&gt;
        &lt;mxCell id=\&quot;1\&quot; parent=\&quot;0\&quot; /&gt;
        &lt;mxCell id=\&quot;OMvDuJK8IPvif_Rg0Vpe-41\&quot; value=\&quot;Actor\&quot; style=\&quot;shape=umlActor;verticalLabelPosition=bottom;verticalAlign=top;html=1;\&quot; vertex=\&quot;1\&quot; parent=\&quot;1\&quot;&gt;
          &lt;mxGeometry x=\&quot;500\&quot; y=\&quot;80\&quot; width=\&quot;30\&quot; height=\&quot;60\&quot; as=\&quot;geometry\&quot; /&gt;
        &lt;/mxCell&gt;
        &lt;mxCell id=\&quot;OMvDuJK8IPvif_Rg0Vpe-42\&quot; value=\&quot;\&quot; style=\&quot;endArrow=classic;html=1;rounded=0;\&quot; edge=\&quot;1\&quot; parent=\&quot;1\&quot;&gt;
          &lt;mxGeometry width=\&quot;50\&quot; height=\&quot;50\&quot; relative=\&quot;1\&quot; as=\&quot;geometry\&quot;&gt;
            &lt;mxPoint x=\&quot;514.66\&quot; y=\&quot;170\&quot; as=\&quot;sourcePoint\&quot; /&gt;
            &lt;mxPoint x=\&quot;514.66\&quot; y=\&quot;220\&quot; as=\&quot;targetPoint\&quot; /&gt;
            &lt;Array as=\&quot;points\&quot;&gt;
              &lt;mxPoint x=\&quot;514.66\&quot; y=\&quot;200\&quot; /&gt;
            &lt;/Array&gt;
          &lt;/mxGeometry&gt;
        &lt;/mxCell&gt;
        &lt;mxCell id=\&quot;OMvDuJK8IPvif_Rg0Vpe-43\&quot; value=\&quot;&amp;lt;span style=&amp;quot;text-align: start; font-size: medium;&amp;quot;&amp;gt;User selects a lesson&amp;amp;nbsp;&amp;lt;/span&amp;gt;\&quot; style=\&quot;rounded=1;whiteSpace=wrap;html=1;\&quot; vertex=\&quot;1\&quot; parent=\&quot;1\&quot;&gt;
          &lt;mxGeometry x=\&quot;450\&quot; y=\&quot;230\&quot; width=\&quot;120\&quot; height=\&quot;60\&quot; as=\&quot;geometry\&quot; /&gt;
        &lt;/mxCell&gt;








   