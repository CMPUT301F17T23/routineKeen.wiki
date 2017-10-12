# Habits

Use Case 1:

US 01.01.01
As a participant, I want to add a new type of habit, giving it a brief title, reason, and date to start.
User Case 1: add habit

| Use Case Name | Add Habit |
|---|---|
| **Participating Actors** | User |
| **Goal** | Add a new type of habit |
| **Trigger** | Participant want to add a new habit |
| **Precondition** | The participant knows the type, title, reason, and start date of habit |
| **PostCondition** | New habit with details is added onto list of habits for the participant to view or edit |
| **Flow** | 1. Participant select the option to add a habit <br> 2. The app prompt the participant to enter the title, reason, comment, and the starting date of practicing the habit <br> 3. Participant enters the details of the habit <br> 4. App will save the details and add habit to participant's list of habits |
| **Exceptions** | 3. Participant enters illegal details for the habit <br> 3.1 App notifies the participant that details entered by participant is illegal <br> 3.2 App prompt again for entering <br> 3.3 Participant enters correct details <br> 3.4 App saves correct details <br> 3.5 Participant fails to fill out mandatory fields <br> 3.6 App notifies the participant for failure to enter mandatory details <br> 3.7 App prompt participant to enter details again <br> 3.8 Participant fills out all fields for habit <br> 3.9 App saves filled out details <br> 4. App is unable to save so some reason <br> 4.1 Habit is not stored, app prompts participant an error has occurred  |
| **Includes** | |
| **Extends** | |
| **Related Artifacts | |
