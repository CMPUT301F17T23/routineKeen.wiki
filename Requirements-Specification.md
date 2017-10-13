[Habits](#habits)<br>
[Habit Events](#habit-events)<br>
[Profile](#profile)<br>
[Habit History](#habit-history)<br>
[Habit Following and Sharing](#habit-following-and-sharing)<br>
[Geolocation and Maps](#geolocation-and-maps)<br>
[Offline Behaviour](#offline-behaviour)<br>
["Wow" Factor](#wow-factor)

## Habits

Use Case 1:

US 01.01.01
As a participant, I want to add a new type of habit, giving it a brief title, reason, and date to start.

| Use Case Name | Add Habit |
|---|---|
| **Participating Actors** | Participant |
| **Goal** | Add a new type of habit |
| **Trigger** | Participant want to add a new habit |
| **Precondition** | The participant knows the type, title, reason, and start date of habit |
| **PostCondition** | New habit with details is added onto list of habits for the participant to view or edit |
| **Flow** | 1. Participant select the option to add a habit <br> 2. The app prompt the participant to enter the title, reason, comment, and the starting date of practicing the habit <br> 3. Participant enters the details of the habit <br> 4. App will save the details and add habit to participant's list of habits |
| **Exceptions** | 3. Participant enters illegal details for the habit <br> 3.1 App notifies the participant that details entered by participant is illegal <br> 3.2 App prompt again for entering <br> 3.3 Participant enters correct details <br> 3.4 App saves correct details <br> 3.5 Participant fails to fill out mandatory fields <br> 3.6 App notifies the participant for failure to enter mandatory details <br> 3.7 App prompt participant to enter details again <br> 3.8 Participant fills out all fields for habit <br> 3.9 App saves filled out details <br> 4. App is unable to save so some reason <br> 4.1 Habit is not stored, app prompts participant an error has occurred  |
| **Includes** | |
| **Extends** | |
| **Related Artifacts** | |

Use Case 2: Planning Habbit

US 01.02.01
As a participant, I want a habit to have a plan for what days of the week it should regularly occur.

| Use Case Name | Planning Habit |
|---|---|
| **Participating Actors** | participant |
| **Goal** | Practice the habit on certain days of the week |
| **Trigger** | Participant plans for which days of the week the habit should occur |
| **Precondition** | Participant knows which days of the week to practice certain habit |
| **PostCondition** | App notifies participant to practice certain habit on weekdays specified by the participant |
| **Flow** | 1. Participant opens app <br> 2. App prompts participant to login <br> 3. Participant logs in <br> 4. App displays screen to show participant of their list of habits <br> 5. Participant selects a habit they want to plan to practice <br> 6. App prompts participant to act on the selected habit, view,edit or delete <br> 7. Participant selects to edit details of habit <br> 8. App displays new screen, showing all habit details, including which days of the week the app should notify the participant to practice the habit (default is none) <br> 9. Participant selects which days of the week should they practice the habit <br> 10. Participant selects the save button after making changes to the habit's details <br> 11. App saves the changes made by participant to database <br> 12. App re-directs participant to the participant's list of habits |
| **Exceptions** | 4.1 Participant has no habits to be shown on the list of habits for them to select |
| **Includes** | Add Habit |
| **Extends** | |
| **Related Artifacts** | |

Use Case 3: View Habit Details

US 01.03.01
As a participant, I want to view a given habit and its details.

| Use Case Name | View Habit Details |
|---|---|
| **Participating Actors** | participant |
| **Goal** | To view the details of a habit |
| **Trigger** | Participant select a habit to view it's details |
| **Precondition** | Participant have a list of at least 1 habits, participant knows which one of the habit to view it's details for |
| **PostCondition** | Participant views the details of selected habit |
| **Flow** | 1. Participant selects a habit from their list of habits <br> 2. App prompts participant to act on the selected habit, to view, edit details, or delete the habit <br> 3. Participant selects option to view the details of the selected habit <br> 4. App displays new screen, showing all details of the habit selected |
| **Exceptions** | 1.1 Participant does not have any habits to be shown or selected |
| **Includes** | |
| **Extends** | |
| **Related Artifacts** | |

Use Case 4: Edit Habit Details

US 01.04.01
As a participant, I want to edit the details of a habit of mine.

| Use Case Name | Edit Habit Details |
|---|---|
| **Participating Actors** | participant |
| **Goal** | The details of a selected habit is edited by the participant |
| **Trigger** | Participant select a habit and select to edit it's details |
| **Precondition** | Participant has at least one habit in their list of habits, participant knows which habit to edit |
| **PostCondition** | The details of a selected habit is edited by the participant, and saved by the app |
| **Flow** | 1. Participant select a habit from their list of habits <br> 2. App prompts participant to act on the selected habit, to view, edit details, or delete the habit <br> 3. Participant selects option to edit the details of the selected habit <br> 4. App displays new screen, showing all details of the habit selected <br> 5. Participant selects a detail and edits it <br> 6. Participant selects the save button <br> 7. App saves the changes to the habit made by the participant <br> 8. App re-directs the participant back to the list of participant habits |
| **Exceptions** | 1.1 Participant does not have any habits to be selected for editing <br> 5.1 Participant fails to fill/fills with illegal input in a mandatory field of details for the selected habit <br> 5.2 App notifies participant that an error and occurred and prompt participant to re-enter the details <br> 5.3 Participant fills in field with correct input and hit save <br> 5.4 App saves the new details |
| **Includes** | |
| **Extends** | |
| **Related Artifacts** | |

Use Case 5: Delete a habit

US 01.05.01
As a participant, I want to delete a habit of mine.

| Use Case Name | Delete a habit |
|---|---|
| **Participating Actors** | participant |
| **Goal** | Delete an existing habit |
| **Trigger** | Participant select a habit to delete |
| **Precondition** | Participant has a list of at least one habit to select and delete, participant knows which habit to delete |
| **PostCondition** | The habit selected to be deleted by the participant is deleted |
| **Flow** | 1. Participant select a habit from their list of habits <br> 2. App prompts participant to act on the selected habit, to view, edit details, or delete the habit <br> 3. Participant selects option to delete the selected habit <br> 4. App deletes the selected habit and updates the list of participant habits |
| **Exceptions** | 1.1 Participant does not have any habits to be selected for removal |
| **Includes** | |
| **Extends** | |
| **Related Artifacts** | |

Use case 6: Habit title and reason

US 01.06.01
As a participant, I want a habit title to be no more than 20 characters and habit reason to be no more than 30 characters.

| Use Case Name | Habit title and reason |
|---|---|
| **Participating Actors** | participant |
| **Goal** | Set a 20 characters limit on habit titles and a 30 characters limit for habit reasons |
| **Trigger** | Participant want to add a habit with title and reason for habit |
| **Precondition** | Participant knows the title and reasoning of their addition habits, participant knows how to navigate the application and add a new habit, participant know how to edit the details such as title and reasoning for an existing habit |
| **PostCondition** | All habits in application have a 20 characters max for habit title, and a 30 characters max on reasoning |
| **Flow** | 1. Participant select the option to add a habit <br> 2. The app prompt the participant to enter the title, reason, comment, and the starting date of practicing the habit <br> 3. Participant enters the details of the habit, with a title no bigger than 20 characters and the reasoning no bigger than 30 characters <br> 4. App will save the details and add habit to participant's list of habits <br> 5. Participant selects a habit for editing <br> 6. Application prompts participant to act on the selected habit, to view, edit details, or delete the habit <br> 7. Participant select to edit habit details <br> 8. Participant changes habit title or reason for under 20 and 30 max characters and clicks save button <br> 9. Application saves the changes made by participant and returns to habit list screen |
| **Exceptions** | 3.1 Participant's input for title or reasoing exceeds the max character limit <br> 3.2 Application notifies the participant an error had occurred relating to the habit title or reason <br> 3.3 Application prompts the participant to try again <br> 3.4 Participant provides correct input <br> 3.5 The correct information is saved by the app <br> 8.1 Participant's input for title or reasoing exceeds the max character limit <br> 8.2 Application notifies the participant an error had occured relating to the habit title or reason <br> 8.3 Application prompts the participant to try again <br> 8.4 Participant provides correct input <br> 8.5 The correct information is saved by the app|
| **Includes** | |
| **Extends** | |
| **Related Artifacts** | |

Use case 7: Checking habits schedule

US 01.07.01
As a participant, I want to see what habits I need to do today.

| Use Case Name | Checking habits schedule |
|---|---|
| **Participating Actors** | Participant |
| **Goal** | Participant is shown a list of all habits they are supposed to practice today |
| **Trigger** | Participant selects the option to view habits scheduled for today |
| **Precondition** | Participant knows how to navigate to the habits scheduled for today, there are habits scheduled to be practiced |
| **PostCondition** | Participant is shown a list of habits scheduled for today |
| **Flow** | 1. Participant selects the option to view habits scheduled for today <br> 2. Application prompts the participant with a dialogue window containing a list of habits scheduled for today <br> 3. Participant selects the option on dialogue window to return to the main application screen |
| **Exceptions** | 1.1 Participant has no habits scheduled for <br> 1.2 Application prompts the participant that there are no habits scheduled for today |
| **Includes** | |
| **Extends** | |
| **Related Artifacts** | |

Use Case 8: Following habits

US 01.08.01
As a participant, I want for each habit type, a visual and statistical habit status indicator to show how closely I am following its plan.

| Use Case Name | Following habits |
|---|---|
| **Participating Actors** | Participant |
| **Goal** | To show the participant how close they are to following the scheduled habits |
| **Trigger** | Participant selects the habit to view details |
| **Precondition** | Participant knows which habit to select for viewing details, there exists habits for participant to view details, participant had actually scheduled habit to be practiced |
| **PostCondition** | Participant is shown how close they are to following their habit practice schedules with a visual and statistical status indicator |
| **Flow** | 1. Participant selects desired habit from participant's list of habits <br> 2. Application prompts participant to act on the selected habit, to view, edit details, or delete the habit <br> 3. Participant selects option to view details of selected habit <br> 4. Application directs participant to new layout page, showing habit schedule, habit details, and visual and statistical status indicator to how closely the habit practice schedule is being followed by participant |
| **Exceptions** | 1.1 Participant has no habits in list |
| **Includes** | |
| **Extends** | |
| **Related Artifacts** | |

## Habit Events

Use case 9: Add habit event

US 02.01.01
As a participant, I want to add a habit event to my habit history when I have done a habit as planned

| Use Case Name | Add habit event |
|---|---|
| **Participating Actors** | participant |
| **Goal** | Participant is able to add a habit event in habit history |
| **Trigger** | Participant selects to add a habit event to the habit history |
| **Precondition** | Participant must have done a habit before adding the event to the habit history |
| **PostCondition** | Habit history shows the habit event that was done |
| **Flow** | 1.Participant opens Habit history window <br> 2. System requests information from database <br> 3. System displays habit history contents <br> 4. Participant Chooses to add a habit event that was done <br> 5. System displays updated habit history contents |
| **Exceptions** | 2.1 Database fails to fetch Habit history contents <br> 2.2 No habit history is displayed <br> 5.1 System does not display new habit event |
| **Includes** | USE CASE 7 |
| **Extends** | |
| **Related Artifacts** | |

Use Case 10: Add habit event comment

US 02.02.01
As a participant, I want a habit event to have an optional comment of no more than 20 characters

| Use Case Name | Add Habit Event Comment |
|---|---|
| **Participating Actors** | participant |
| **Goal** | Add a comment in a habit event |
| **Trigger** | Participant wants to add a comment to a habit event |
| **Precondition** | Participant has at least one habit events and knows the comments the participant wants to put in |
| **PostCondition** | Habit event includes a comment no longer than 20 characters |
| **Flow** | 1 . Participant selects habit events to add comments <br> 2. System prompts participant to add comments <br> 3. Participant inputs comments <br> 4. System updates habit events |
| **Exceptions** | 3.1 Comment is longer than 20 characters <br> 4.1 System fails to update habit events |
| **Includes** | |
| **Extends** | |
| **Related Artifacts** | |

Use Case 11: Add Habit Event Photo

US 02.03.01
As a participant, I want a habit event to have an optional photograph to record what happened.

| Use Case Name | Add Habit Event Photo |
|---|---|
| **Participating Actors** | participant |
| **Goal** | Add a photo in habit event |
| **Trigger** | Participant wants to add a photo to a habit event |
| **Precondition** | Participant has at least one habit event and has a photograph to add to the habit event |
| **PostCondition** | Habit event includes a photograph recording the habit event |
| **Flow** | 1 . Participant selects habit events to add photo <br> 2. System prompts participant to add photo <br> 3. Participant uploads photo <br> 4. System updates Habit events |
| **Exceptions** | 1.1 Habit event has photo <br> 4.1 System fails to update habit events |
| **Includes** | |
| **Extends** | |
| **Related Artifacts** | |

Use Case 12: View Habit Event

US 02.04.01
As a participant, I want to view a given habit event and all its available details.

| Use Case Name | View Habit Event |
|---|---|
| **Participating Actors** | participant |
| **Goal** | Participant is able to see details of the Habit Event  |
| **Trigger** | Participant selects to see details of a habit event |
| **Precondition** | Participant has Habit Events to select and knows which event they would like to choose |
| **PostCondition** | System displays details of Habit event |
| **Flow** | 1. Participant selects Habit event from history <br> 2. System retrieves information of Habit event <br> 3. System displays information about habit event |
| **Exceptions** | 2.1 System fails to fetch habit event <br> 2.2 Habit event details not displayed |
| **Includes** | |
| **Extends** | |
| **Related Artifacts** | |

Use Case 13: Edit Habit Event

US 02.05.01
As a participant, I want to edit the details of a habit event of mine.

| Use Case Name | Edit Habit Event |
|---|---|
| **Participating Actors** | participant |
| **Goal** | Change details of Habit event  |
| **Trigger** | Participant wants to edit event information |
| **Precondition** | Participant has Habit Events to select |
| **PostCondition** | System displays updated details of Habit event |
| **Flow** | 1 . Participant selects Habit event to update from history <br> 2. System retrieves information of Habit event <br> 3. System prompts participant to edit existing information <br> 4. Participant inputs new information <br> 5. System updates and displays new details of event |
| **Exceptions** | 2.1 System fails to fetch habit event <br> 2.2 Habit event details not displayed |
| **Includes** | |
| **Extends** | |
| **Related Artifacts** | |

Use Case 14: Delete Habit event

US 02.06.01
As a participant, I want to delete a habit event of mine.

| Use Case Name | Delete Habit Event |
|---|---|
| **Participating Actors** | participant |
| **Goal** | Remove Habit event from history  |
| **Trigger** | Participant chooses to delete habit |
| **Precondition** | Participant has Habit Events to select and selected the event |
| **PostCondition** | The habit event is removed |
| **Flow** | 1 . Participant selects Habit event to remove from history <br> 2. System prompts Participant to confirm <br> 3. Participant confirms or cancels <br> 4. System removes items <br> 5.  System displays Habit events without the deleted event |
| **Exceptions** | 4.1 System fails to delete event <br> 5.2 System restores deleted event |
| **Includes** | |
| **Extends** | |
| **Related Artifacts** | |

Use Case 15: Restrict Photo Size

US 02.07.01
As a system administrator, I want the storage for each photographic image to be under 65536 bytes.

| Use Case Name | Restrict Photo Size |
|---|---|
| **Participating Actors** | System Administrator |
| **Goal** | Restrict photograph size to conserve space  |
| **Trigger** | SysAdmin indicates they would like to specify a constraint |
| **Precondition** | SysAdmin is aware of the constraint they would like to place |
| **PostCondition** | The system photo file is restricted to 65536 bytes |
| **Flow** | 1 . SysAdmin indicates they want to restrict image size <br> 2. System prompts SysAdmin to enter a value in bytes for photographs <br> 3. SysAdmin inputs 65536 <br> 4. System logs value and begins to constraint photograph sizes to the value. |
| **Exceptions** | |
| **Includes** | |
| **Extends** | |
| **Related Artifacts** | |

## Profile

Use case 16: Profile

US 03.01.01
As a participant, I want to be uniquely identifiable.

| Use Case Name | Profile |
|---|---|
| **Participating Actors** | Participants |
| **Goal** | Participant can sign up, entering a profile name, and then be uniquely identifiable well logging into the application in the future.  |
| **Trigger** | Participant signs up for an account, or logs in with their created profile. |
| **Precondition** | |
| **PostCondition** | Participant is logged into the application with their unique account, habits, etc. |
| **Flow** | 1. Create a new participant, or select to login with a preexisting account. <br> Participant is logged into the application and is distinguishable from other participants (i.e., has their own set of habits, events, etc. |
| **Exceptions** | |
| **Includes** | |
| **Extends** | |
| **Related Artifacts** | |

## Habit History

Use case 17: View Habit History

US 04.01.01
As a participant, I want to view as a list my habit history, sorted in reverse chronological order (most recent coming first).

| Use Case Name | View Habit History |
|---|---|
| **Participating Actors** | participant |
| **Goal** | View as a list, the participant's habit history, sorted by most recent event first.  |
| **Trigger** | participant selects to see the habit history view. |
| **Precondition** | Habit events have occurred, for created habits. |
| **PostCondition** | System displays history of the habit, in the correct sorted order. |
| **Flow** | 1. participant selects habit history <br> System fetches history, displays it in a list view, and sorts it by most recent event first |
| **Exceptions** | 2.1.1 System fails to fetch data <br> 2.1.2 Displays error to participant returns to previous screen <br> 2.2.1 No habit history <br> 2.2.2 System dispalys no history alert in view|
| **Includes** | |
| **Extends** | |
| **Related Artifacts** | |

Use case 18: Filter Habit History

US 04.02.01
As a participant, I want to filter my habit history list to show only a particular type of habit.

| Use Case Name | Filter Habit History |
|---|---|
| **Participating Actors** | participant |
| **Goal** | Be able to filter habit history by a habit type. |
| **Trigger** | participant selects the filter button and selects a habit type to filter by. |
| **Precondition** | Habit types exist. |
| **PostCondition** | System displays habit history for only selected habit type filter. |
| **Flow** | 1. participant selects habit history <br> 2. System fetches history, displays it in a list view, and sorts it by most recent event. <br> 3. participant clicks filter button <br> System fetches habit types and displays a popup list for participant to choose from. <br> 5. participant selects a habit type <br> 6. System filters list to only include habit history for the selected habit type. |
| **Exceptions** | |
| **Includes** | |
| **Extends** | View Habit History|
| **Related Artifacts** | |

Use case 19: Filter habit history by habit event comment

US 04.03.01
As a participant, I want to filter my habit history list to show only habit events whose comment text contains a given word.

| Use Case Name | Filter Habit History By Habit Event Comment |
|---|---|
| **Participating Actors** | participant |
| **Goal** | Be able to filter habit history by habit events whose comment text contains a given word. |
| **Trigger** | participant selects filter button, then the filter by event comment text choice, enters some text, then presses okay. |
| **Precondition** | participant has habits with events containing certain text they want to filter by. |
| **PostCondition** | Habit history list is filtered by the text the participant entered, meaning only habit events containg that comment text are present. |
| **Flow** | 1. Steps 1-3 of Use case 18 <br> 2. participant selects filter by comment text <br> 3. System prompts participant for text <br> participant enters text and presses okay. <br> System filters habit history by events containing text in comment section. |
| **Exceptions** | |
| **Includes** | |
| **Extends** | View Habit History|
| **Related Artifacts** | |

## Habit Following and Sharing

Use case 20: Habit Follow Request

US 05.01.01
As a participant, I want to ask another participant to follow the statuses of all their habits, and follow for each of their habits, its most recent event.

| Use Case Name | Filter Habit History |
|---|---|
| **Participating Actors** | participant |
| **Goal** | As a participant, be able to request to follow another participants statuses of all their habits, and follow for each of their habits, its most recent event. |
| **Trigger** | participant searches for another participant, clicks on their profile, clicks on the follow button. |
| **Precondition** | participant has a participant in mind they would like to search for and follow. |
| **PostCondition** | Follow request is sent to other participant. |
| **Flow** | 1. Search for other participant, select their profile <br> 2. System shows brief private view of participants account <br> 3. participant selects follow on the participants profile <br> 4. System sends request to follow to other participant |
| **Exceptions** | |
| **Includes** | |
| **Extends** | |
| **Related Artifacts** | |

Use case 21: Accept Follow Request

US 05.02.01
As a participant, I want to grant another participant permission to follow the statuses of all my habits, and follow for each of my habits, its most recent event.

| Use Case Name | Accept Follow Request |
|---|---|
| **Participating Actors** | Multiple participants |
| **Goal** | participant is able to accept another participants request to follow them. participant who sent the follow request is then able to see the habit statuses of all the participants habits, and follow for each of the participants habits, the most recent event. |
| **Trigger** | participant presses the accept button of a follow request from another participant. |
| **Precondition** | Another participant has sent a follow request. |
| **PostCondition** | Other participant who sent follow request can now see habit statuses of this participant, as well as most recent event of each of this participants |
| **Flow** | 1. participant navigates to requests page by pressing a button. <br> 2. System shows a view with all follow requests from other participants. <br> participant accepts a follow request from another participant. |
| **Exceptions** | |
| **Includes** | Habit Follow Request |
| **Extends** | |
| **Related Artifacts** | |

Use case 22: View Followed Participant's Habit Statuses

US 05.03.01
As a participant, I want to view as a list the habit statuses of the participants I am granted to follow, ordered by participant identifier then habit title.

| Use Case Name | View Followed Participant's Habit Statuses |
|---|---|
| **Participating Actors** | participant |
| **Goal** | participant is able to view as a list the habit statuses of other participants that they are following. The list is ordered by participant identifier then habit title.  |
| **Trigger** | participant navigates to the followed participants habit feed view. |
| **Precondition** | participant is following other participants (i.e., the other participants have accepted this participants follow request). |
| **PostCondition** | Participant can view as a list the habit statuses of the participants they are following. The list is ordered by participant identifier then habit title. |
| **Flow** | |
| **Exceptions** | |
| **Includes** | Habit Follow Request, Accept Follow Request |
| **Extends** | |
| **Related Artifacts** | |

## Geolocation and Maps

Use case 23: Add Location

US 06.01.01
As a participant, I want to optionally attach my current location to a habit event.

| Use Case Name | Add Location |
|---|---|
| **Participating Actors** | Participant |
| **Goal** | Participant’s able to attach current location to habit event.  |
| **Trigger** | Participant selects attach current location option on a habit event. |
| **Precondition** | Participant is able to get current location. |
| **PostCondition** | Participant’s attached location becomes visible with the habit event. |
| **Flow** | 1 . Participant Selects habit event to add location <br> 2.  System Prompts Participant to add location <br> 3.  Participant inputs their current location <br> 4.  System updates habit events <br>|
| **Exceptions** | 1.1 Habit event has a location <br> 3.1 Participant must have locations/GPS on <br> 4.1 System fails to update Habit event |
| **Includes** | |
| **Extends** | |
| **Related Artifacts** | |

Use Case 24: Map Events

US 06.02.01
As a participant, I want to see a map of the habit events (that have locations) from my filtered habit history list.

| Use Case Name | Map Events |
|---|---|
| **Participating Actors** | Participant |
| **Goal** | Participant’s able to see habit events, from a filtered habit history list, on a map based on their attached locations. |
| **Trigger** | Participant selects map while filter for habit history is on. |
| **Precondition** | Participant must have access to habit history list and have been able to save location. |
| **PostCondition** | Map of habit events from the history list, that have locations, becomes visible to participant. |
| **Flow** | 1 . Participant selects to have a map of habit events from history that have locations shown as a map <br> 2. System fetches habit events that have location in a (filtered) history of events <br> 3. System displays a map to the participant with locations associated to habit events |
| **Exceptions** | 1.1 There are no bait events with locations <br> 2.1 System fails to fetch habit events from history that have locations <br> 3.1 System shows locations of habit events with no locations <br> 3.2 System fails to show habit events with locations <br> 3.3 System fails to show map |
| **Includes** | |
| **Extends** | |
| **Related Artifacts** | |

Use Case 25: Map Events Following

US 06.03.01
As a participant, I want to see a map of the recent habit events (that have locations) from participants I am following.

| Use Case Name | Map Events Following |
|---|---|
| **Participating Actors** | Participant |
| **Goal** | Participant’s able to see recent habit events on a map. |
| **Trigger** | Participant selects map option on recent events page. |
| **Precondition** | Participant must have access to a ‘recent list’ of habits and they must be able to save location in the first place. |
| **PostCondition** | Map of habit events from the recent list, that have locations, becomes visible to participant. |
| **Flow** | 1 . Participant selects to have a map of habit events from his/her following participants<br> 2. System fetches participants whom the participant is following’s most recent habit event that have locations <br> 3. System displays a map of habit events with locations associated to participants that the participant is following |
| **Exceptions** | 1.1 participant has no participants that he/she is following <br> 1.2 Participants have no recent habit events with locations <br> 2.1 System fails to fetch habit events from participants <br> 3.1 System shows locations of events with no locations <br> 3.2 System fails to show events with locations <br> 3.3 System fails to show map |
| **Includes** | |
| **Extends** | |
| **Related Artifacts** | |

Use Case 26: Habit events within 5 Km

US 06.04.01
As a participant, I want to highlight habit events of mine or by participants I am following that are within 5 km of my current location.

| Use Case Name | Habit Events Within 5 Km |
|---|---|
| **Participating Actors** | Participant |
| **Goal** | Participant finds habit events nearby. |
| **Trigger** | Participant requests nearby items. |
| **Precondition** |Participant can get their location. |
| **PostCondition** | Shows habit events for participant and whoever they’re following within 5km. |
| **Flow** | 1 . Participant selects to have a map of habit events from history and history of participants who the participant is following <br> 2. System fetches participant’s events with locations and participants whom the participant is following’s events <br> 3. System displays events within 5 km of current location <br>|
| **Exceptions** | 1.1 participant has no participants that he/she is following <br> 1.2 Participants have no events with locations <br> 2.1 System fails to fetch habit events from history from participant and participants <br> 3.1 System fails to show map <br> 3.2 System shows locations outside of 5km <br> 3.3 System shows locations of events with no locations <br> 3.4 System fails to show events with locations within 5km |
| **Includes** | |
| **Extends** | |
| **Related Artifacts** | |

## Offline Behaviour

Use Case 27

US 07.01.01
As a participant, I want to add, edit, or delete a habit event while offline, and have any of these changes synchronized once I get connectivity.

| Use Case Name | Offline Activity |
|---|---|
| **Participating Actors** | Participant |
| **Goal** | Save changes made offline, upload changes on reconnection |
| **Trigger** | Participant edits some Habit or Habit Event data |
| **Precondition** | Device is not connected to the internet |
| **PostCondition** | Online data correctly updated |
| **Flow** | 1. Participant makes changes to habit list or habit event list <br> 2. System saves changes locally <br> 3. System regains internet connection <br> 4. System uploads local changes to server |
| **Exceptions** | 1.1 Internet connection failure |
| **Includes** | |
| **Extends** | |
| **Related Artifacts** | |

## "Wow" Factor