<html>
<body>
<h1>Product Backlog</h1>
<p>
Product Backlog

This backlog lists all user stories for the Event Lottery System App (CMPUT 301 project), grouped by role and sorted roughly by priority and complexity.
To see a detailed view of user stories in progress, see our [Linko board here!](https://github.com/orgs/CMPUT301F25virtue1/projects/1/views/1)

We have assigned each user story a risk level from low–high, and story points on a scale from 1–7 based on an average of each member's interpretation of the user stories.
This backlog is not final — expect the story points and risk levels to change as the project continues.</p>

User Story Code | User Story Description | Risk Level | Story Points
-- | -- | -- | --
US 01.01.01 | As an entrant, I want to join the waiting list for a specific event. | high | 6
US 01.01.02 | As an entrant, I want to leave the waiting list for a specific event. | medium | 5
US 01.01.03 | As an entrant, I want to be able to see a list of events that I can join the waiting list for. | medium | 5
US 01.01.04 | As an entrant, I want to filter events by my interests and availability. | high | 6
US 01.02.01 | As an entrant, I want to provide my personal information (name, email, optional phone). | medium | 4
US 01.02.02 | As an entrant I want to update information such as name, email and contact information on my profile | medium | 4
US 01.02.03 | As an entrant, I want to have a history of events I have registered for, whether I was selected or not. | high | 6
US 01.02.04 |As an entrant, I want to delete my profile if I no longer wish to use the app. | medium | 4
US 01.04.01 | As an entrant I want to receive notification when I am chosen to participate from the waiting list (when I "win" the lottery)| high | 6
US 01.04.02 | As an entrant I want to receive notification of when I am not chosen on the app (when I "lose" the lottery) | medium | 5
US 01.04.03 | As an entrant I want to opt out of receiving notifications from organizers and admins | medium | 5
US 01.05.01 | As an entrant I want another chance to be chosen from the waiting list if a selected user declines an invitation to sign up. | high | 6
US 01.05.02 | As an entrant I want to be able to accept the invitation to register/sign up when chosen to participate in an event. | medium | 5
US 01.05.03 | As an entrant I want to be able to decline an invitation when chosen to participate in an event. | medium | 5
US 01.05.04 | As an entrant, I want to know how many total entrants are on the waiting list for an event. | low | 3
US 01.05.05 | As an entrant, I want to be informed about the criteria or guidelines for the lottery selection process. | low | 2
US 01.06.01 |  As an entrant I want to view event details within the app by scanning the promotional QR code. | high | 6
US 01.06.02 | As an entrant I want to be able to be sign up for an event by from the event details. | high | 6
US 01.07.01 | As an entrant, I want to be identified by my device, so that I don't have to use a username and password. | medium | 3
US 02.01.01 | As an organizer, I want to create a new event and generate a QR code. | medium | 2
US 02.01.04 | As an organizer, I want to set a registration period for my event. | high | 3
US 02.02.01 | As an organizer, I want to view the list of entrants in my waiting list. | medium | 3
US 02.02.02 | As an organizer, I want to view on a map where entrants joined from. | high | 4
US 02.02.03 | As an organizer, I want to enable or disable geolocation requirements. | medium | 2
US 02.03.01 | As an organizer, I want to limit how many entrants can join the waiting list. | medium | 3
US 02.04.01 | As an organizer, I want to run the lottery to select entrants for participation. | low | 2
US 02.04.02 | As an organizer I want to update an event poster to provide visual information to entrants. | low | 2
US 02.05.01 | As an organizer I want to send a notification to chosen entrants to sign up for events.This is the notification that they "won" the lottery. | low | 2
US 02.05.02 | As an organizer I want to set the system to sample a specified number of attendees to register for the event.| high | 4
US 02.05.03 | As an organizer I want to be able to draw a replacement applicant from the pooling system when a previously selected applicant cancels or rejects the invitation.| low | 2
US 02.06.01 | As an organizer I want to view a list of all chosen entrants who are invited to apply.| medium | 4
US 02.06.02 | As an organizer I want to see a list of all the cancelled entrants.| medium | 6
US 02.06.03 | As an organizer I want to see a final list of entrants who enrolled for the event.| medium | 3
US 02.06.04 | As an organizer I want to cancel entrants that did not sign up for the event.| low | 2
US 02.06.05 | As an organizer I want to export a final list of entrants who enrolled for the event in CSV format| medium | 5
US 02.07.01 | As an organizer I want to send notifications to all entrants on the waiting list | medium | 2
US 02.07.02 | As an organizer I want to send notifications to all selected entrants | medium | 2
US 02.07.03 | As an organizer I want to send a notification to all cancelled entrants | medium | 2
US 03.01.01 | As an administrator, I want to be able to remove events | low | 2
US 03.02.01 | As an administrator, I want to be able to remove profiles | medium | 5
US 03.03.01 | As an administrator, I want to be able to remove images | low | 2
US 03.04.01 | As an administrator, I want to be able to browse events | medium | 3
US 03.05.01 | As an administrator, I want to be able to browse profiles | medium | 4
US 03.06.01 | As an administrator, I want to be able to browse images that are uploaded so I can remove them if necessary. | medium | 5
US 03.07.01 | As an administrator I want to remove organizers that violate app policy | high | 6
US 03.08.01 | As an administrator, I want to review logs of all notifications sent to entrants by organizers | high | 6

<hr>
<h3>🧩 Key Features Summary</h3>
<ul>
<li>
<p><strong>Pooling System</strong> – organizers draw winners from a waiting list.</p>
</li>
<li>
<p><strong>QR Code Scanning</strong> – entrants can scan event posters to join or view details.</p>
</li>
<li>
<p><strong>Firebase Integration</strong> – event, attendee, and check-in data stored in Firebase.</p>
</li>
<li>
<p><strong>Role Separation</strong> – entrant / organizer / admin each have unique permissions.</p>
</li>
<li>
<p><strong>Image Upload &amp; Geolocation</strong> – optional poster and map verification.</p>
</li>
</ul>
<hr>

<h2>User Story References (with mockups)</h2>
<p><a href="https://github.com/CMPUT301F22T02/well-fed/issues/1">US 01.01.01</a><br>
<img src="https://user-images.githubusercontent.com/84103219/195940910-50f9e36d-8668-48fd-9c31-1773d820759f.png" alt="US 01.01.01"></p>
<p><a href="https://github.com/CMPUT301F22T02/well-fed/issues/2">US 01.02.01</a><br>
<img src="https://user-images.githubusercontent.com/84103219/195943173-1c73686f-e124-4994-a14e-01aeeae27781.png" alt="US 01.02.01"></p>
<p><a href="https://github.com/CMPUT301F22T02/well-fed/issues/3">US 01.03.01</a><br>
<img src="https://user-images.githubusercontent.com/84103219/195942051-b185ac5e-213b-4e15-9727-a53e500f931f.png" alt="US 01.03.01"></p>
<p><a href="https://github.com/CMPUT301F22T02/well-fed/issues/4">US 01.04.01</a><br>
<img src="https://user-images.githubusercontent.com/84103219/195942101-0e3a817b-46f3-41c9-8b2a-e3756131c3d2.png" alt="US 01.04.01"></p>
<p><a href="https://github.com/CMPUT301F22T02/well-fed/issues/5">US 01.05.01</a><br>
<img src="https://user-images.githubusercontent.com/84103219/195942157-d573fe30-94b2-4256-99b6-03938a79940f.png" alt="US 01.05.01"></p>
<p><a href="https://github.com/CMPUT301F22T02/well-fed/issues/6">US 01.06.01</a><br>
<img src="https://user-images.githubusercontent.com/84103219/195942210-69acc948-4bfe-4fdb-954d-b40b261f0280.png" alt="US 01.06.01"></p>
<p><a href="https://github.com/CMPUT301F22T02/well-fed/issues/7">US 02.01.01</a><br>
<img src="https://user-images.githubusercontent.com/84103219/195942255-592c8db6-02ac-490d-a1b2-2e687d806260.png" alt="US 02.01.01"></p>
<p><a href="https://github.com/CMPUT301F22T02/well-fed/issues/8">US 02.02.01</a><br>
<img src="https://user-images.githubusercontent.com/84103219/195942355-793d28b6-aa99-4627-b917-4f6fd2b2f512.png" alt="US 02.02.01"></p>
<p><a href="https://github.com/CMPUT301F22T02/well-fed/issues/9">US 02.03.01</a><br>
<img src="https://user-images.githubusercontent.com/84103219/195942387-c196c06b-b92e-412f-9651-6a477950a5e2.png" alt="US 02.03.01"></p>
<p><a href="https://github.com/CMPUT301F22T02/well-fed/issues/10">US 02.04.01</a><br>
<img src="https://user-images.githubusercontent.com/84103219/195942438-ae3af73b-363b-4bfc-b67f-e15dfa931e32.png" alt="US 02.04.01"></p>
<p><a href="https://github.com/CMPUT301F22T02/well-fed/issues/11">US 02.05.01</a><br>
<img src="https://user-images.githubusercontent.com/84103219/195942484-f380b18f-90b4-4a23-b1eb-2379e313a622.png" alt="US 02.05.01"></p>
<p><a href="https://github.com/CMPUT301F22T02/well-fed/issues/12">US 02.06.01</a><br>
<img src="https://user-images.githubusercontent.com/84103219/195942532-99037de0-d664-4d0b-a128-e8f61fa927d5.png" alt="US 02.06.01"></p>
<p><a href="https://github.com/CMPUT301F22T02/well-fed/issues/13">US 02.07.01</a><br>
<img src="https://user-images.githubusercontent.com/84103219/195942579-f04cbfe9-746f-48ec-a193-0c1448f86224.png" alt="US 02.07.01"></p>
<p><a href="https://github.com/CMPUT301F22T02/well-fed/issues/14">US 02.08.01</a><br>
<img src="https://user-images.githubusercontent.com/84103219/195942631-85212894-5dd9-4e7f-996c-0c39afbe768f.png" alt="US 02.08.01"></p>
<p><a href="https://github.com/CMPUT301F22T02/well-fed/issues/15">US 03.01.01</a><br>
<img src="https://user-images.githubusercontent.com/84103219/195942730-8c30eb1f-f621-4b34-bc1b-5d8845a2dbc2.png" alt="US 03.01.01"></p>
<p><a href="https://github.com/CMPUT301F22T02/well-fed/issues/16">US 03.02.01</a><br>
<img src="https://user-images.githubusercontent.com/84103219/195942758-daedfb11-b3a5-49df-8732-03306212673c.png" alt="US 03.02.01"></p>
<p><a href="https://github.com/CMPUT301F22T02/well-fed/issues/17">US 04.01.01</a><br>
<img src="https://user-images.githubusercontent.com/84103219/195942851-c3fd9ef6-f105-4332-a0d4-dd7cef075124.png" alt="US 04.01.01"></p>
<p><a href="https://github.com/CMPUT301F22T02/well-fed/issues/18">US 04.02.01</a><br>
<img src="https://user-images.githubusercontent.com/84103219/195942892-3c3c348b-40f4-4e4f-abd1-d37ccb21e57e.png" alt="US 04.02.01"></p>
<p><a href="https://github.com/CMPUT301F22T02/well-fed/issues/19">US 04.03.01</a><br>
<img src="https://user-images.githubusercontent.com/84103219/195942929-8e042471-b5fd-4fb0-94a9-0aa51fca90d0.png" alt="US 04.03.01"></p>
<p><a href="https://github.com/CMPUT301F22T02/well-fed/issues/20">US 04.04.01</a><br>
<img src="https://user-images.githubusercontent.com/84103219/195942963-d7c512f5-29d6-41b0-a3bc-238383afb306.png" alt="US 04.04.01"></p>
<p><a href="https://github.com/CMPUT301F22T02/well-fed/issues/21">US 04.05.01</a><br>
<img src="https://user-images.githubusercontent.com/84103219/195943001-1916765d-7932-4780-a330-1b8621c95cd4.png" alt="US 04.05.01"></p></body></html><!--EndFragment-->
</body>
</html>Here’s your content converted to clean Markdown:

# Product Backlog

This page contains all of the user stories planned to be added to 0xFFFFFF, sorted by highest risk level and story points. Future plans for implementing user stories (e.g., in-progress and planned updates) will be maintained in their own separate locations. To see a detailed view of user stories in progress, see our [[Kanban board here!](https://github.com/orgs/CMPUT301F22T02/projects/2)](https://github.com/orgs/CMPUT301F22T02/projects/2)

We have assigned each user story a risk level from low–high, and story points on a scale from 1–7 based on an average of each member's interpretation of the user stories. This backlog is not final — expect the story points and risk levels to change as the project continues.

| User Story Code | User Story Description                                                                                                                                           | Risk level | Story Points |
| --------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------- | ------------ |
| US 01.01.01     | As a meal planner, I want to add an ingredient, with a brief description, best before date, location, amount, unit, and ingredient category.                     | high       | 6            |
| US 02.01.01     | As a meal planner, I want to add a recipe, with title, preparation time, number of servings, recipe category, comments, photograph, and list of ingredients.     | high       | 6            |
| US 02.02.01     | As a meal planner, I want to add an ingredient to a recipe, with a brief description, amount, unit, and ingredient category.                                     | high       | 6            |
| US 03.01.01     | As a meal planner, I want to make a meal plan, for several upcoming days of meals, based on choosing from my recipes or individually from my ingredient storage. | high       | 6            |
| US 04.03.01     | As a meal planner, I want to sort the shopping list of ingredients by description or category.                                                                   | high       | 5            |
| US 04.05.01     | As a meal planner, I want to add ingredients I have picked up to my ingredient storage, reminding me to complete details like location, actual amount, and unit. | high       | 5            |
| US 02.08.01     | As a meal planner, I want to sort the list of recipes by title, preparation time, number of servings, or recipe category.                                        | medium     | 4            |
| US 01.03.01     | As a meal planner, I want to edit the details of an ingredient.                                                                                                  | medium     | 4            |
| US 01.06.01     | As a meal planner, I want to sort the list of ingredients by description, best before date, location, and ingredient category.                                   | medium     | 4            |
| US 02.05.01     | As a meal planner, I want to edit the details of a recipe, including the ingredients.                                                                            | medium     | 3            |
| US 03.02.01     | As a meal planner, I want to scale my recipes to adjust the number of servings for the meal plan.                                                                | medium     | 3            |
| US 04.01.01     | As a meal planner, I want to view a shopping list of ingredients that I need to buy, based on my ingredient storage and meal plan.                               | medium     | 3            |
| US 04.02.01     | As a meal planner, I want each ingredient on the shopping list to show its description, amount, unit, and ingredient category.                                   | low        | 2            |
| US 04.04.01     | As a meal planner, I want to note that I have picked up an ingredient on the shopping list.                                                                      | low        | 2            |
| US 01.02.01     | As a meal planner, I want to view an ingredient and its details.                                                                                                 | low        | 1            |
| US 01.04.01     | As a meal planner, I want to delete an ingredient.                                                                                                               | low        | 1            |
| US 01.05.01     | As a meal planner, I want to see a list of my ingredients.                                                                                                       | low        | 1            |
| US 02.03.01     | As a meal planner, I want to delete an ingredient from a recipe.                                                                                                 | low        | 1            |
| US 02.04.01     | As a meal planner, I want to view a recipe and its details.                                                                                                      | low        | 1            |
| US 02.06.01     | As a meal planner, I want to delete a recipe.                                                                                                                    | low        | 1            |
| US 02.07.01     | As a meal planner, I want to see a list of my recipes.                                                                                                           | low        | 1            |

## User Story References (with mockups)

[[US 01.01.01](https://github.com/CMPUT301F22T02/well-fed/issues/1)](https://github.com/CMPUT301F22T02/well-fed/issues/1)
![US 01.01.01](https://user-images.githubusercontent.com/84103219/195940910-50f9e36d-8668-48fd-9c31-1773d820759f.png)

[[US 01.02.01](https://github.com/CMPUT301F22T02/well-fed/issues/2)](https://github.com/CMPUT301F22T02/well-fed/issues/2)
![US 01.02.01](https://user-images.githubusercontent.com/84103219/195943173-1c73686f-e124-4994-a14e-01aeeae27781.png)

[[US 01.03.01](https://github.com/CMPUT301F22T02/well-fed/issues/3)](https://github.com/CMPUT301F22T02/well-fed/issues/3)
![US 01.03.01](https://user-images.githubusercontent.com/84103219/195942051-b185ac5e-213b-4e15-9727-a53e500f931f.png)

[[US 01.04.01](https://github.com/CMPUT301F22T02/well-fed/issues/4)](https://github.com/CMPUT301F22T02/well-fed/issues/4)
![US 01.04.01](https://user-images.githubusercontent.com/84103219/195942101-0e3a817b-46f3-41c9-8b2a-e3756131c3d2.png)

[[US 01.05.01](https://github.com/CMPUT301F22T02/well-fed/issues/5)](https://github.com/CMPUT301F22T02/well-fed/issues/5)
![US 01.05.01](https://user-images.githubusercontent.com/84103219/195942157-d573fe30-94b2-4256-99b6-03938a79940f.png)

[[US 01.06.01](https://github.com/CMPUT301F22T02/well-fed/issues/6)](https://github.com/CMPUT301F22T02/well-fed/issues/6)
![US 01.06.01](https://user-images.githubusercontent.com/84103219/195942210-69acc948-4bfe-4fdb-954d-b40b261f0280.png)

[[US 02.01.01](https://github.com/CMPUT301F22T02/well-fed/issues/7)](https://github.com/CMPUT301F22T02/well-fed/issues/7)
![US 02.01.01](https://user-images.githubusercontent.com/84103219/195942255-592c8db6-02ac-490d-a1b2-2e687d806260.png)

[[US 02.02.01](https://github.com/CMPUT301F22T02/well-fed/issues/8)](https://github.com/CMPUT301F22T02/well-fed/issues/8)
![US 02.02.01](https://user-images.githubusercontent.com/84103219/195942355-793d28b6-aa99-4627-b917-4f6fd2b2f512.png)

[[US 02.03.01](https://github.com/CMPUT301F22T02/well-fed/issues/9)](https://github.com/CMPUT301F22T02/well-fed/issues/9)
![US 02.03.01](https://user-images.githubusercontent.com/84103219/195942387-c196c06b-b92e-412f-9651-6a477950a5e2.png)

[[US 02.04.01](https://github.com/CMPUT301F22T02/well-fed/issues/10)](https://github.com/CMPUT301F22T02/well-fed/issues/10)
![US 02.04.01](https://user-images.githubusercontent.com/84103219/195942438-ae3af73b-363b-4bfc-b67f-e15dfa931e32.png)

[[US 02.05.01](https://github.com/CMPUT301F22T02/well-fed/issues/11)](https://github.com/CMPUT301F22T02/well-fed/issues/11)
![US 02.05.01](https://user-images.githubusercontent.com/84103219/195942484-f380b18f-90b4-4a23-b1eb-2379e313a622.png)

[[US 02.06.01](https://github.com/CMPUT301F22T02/well-fed/issues/12)](https://github.com/CMPUT301F22T02/well-fed/issues/12)
![US 02.06.01](https://user-images.githubusercontent.com/84103219/195942532-99037de0-d664-4d0b-a128-e8f61fa927d5.png)

[[US 02.07.01](https://github.com/CMPUT301F22T02/well-fed/issues/13)](https://github.com/CMPUT301F22T02/well-fed/issues/13)
![US 02.07.01](https://user-images.githubusercontent.com/84103219/195942579-f04cbfe9-746f-48ec-a193-0c1448f86224.png)

[[US 02.08.01](https://github.com/CMPUT301F22T02/well-fed/issues/14)](https://github.com/CMPUT301F22T02/well-fed/issues/14)
![US 02.08.01](https://user-images.githubusercontent.com/84103219/195942631-85212894-5dd9-4e7f-996c-0c39afbe768f.png)

[[US 03.01.01](https://github.com/CMPUT301F22T02/well-fed/issues/15)](https://github.com/CMPUT301F22T02/well-fed/issues/15)
![US 03.01.01](https://user-images.githubusercontent.com/84103219/195942730-8c30eb1f-f621-4b34-bc1b-5d8845a2dbc2.png)

[[US 03.02.01](https://github.com/CMPUT301F22T02/well-fed/issues/16)](https://github.com/CMPUT301F22T02/well-fed/issues/16)
![US 03.02.01](https://user-images.githubusercontent.com/84103219/195942758-daedfb11-b3a5-49df-8732-03306212673c.png)

[[US 04.01.01](https://github.com/CMPUT301F22T02/well-fed/issues/17)](https://github.com/CMPUT301F22T02/well-fed/issues/17)
![US 04.01.01](https://user-images.githubusercontent.com/84103219/195942851-c3fd9ef6-f105-4332-a0d4-dd7cef075124.png)

[[US 04.02.01](https://github.com/CMPUT301F22T02/well-fed/issues/18)](https://github.com/CMPUT301F22T02/well-fed/issues/18)
![US 04.02.01](https://user-images.githubusercontent.com/84103219/195942892-3c3c348b-40f4-4e4f-abd1-d37ccb21e57e.png)

[[US 04.03.01](https://github.com/CMPUT301F22T02/well-fed/issues/19)](https://github.com/CMPUT301F22T02/well-fed/issues/19)
![US 04.03.01](https://user-images.githubusercontent.com/84103219/195942929-8e042471-b5fd-4fb0-94a9-0aa51fca90d0.png)

[[US 04.04.01](https://github.com/CMPUT301F22T02/well-fed/issues/20)](https://github.com/CMPUT301F22T02/well-fed/issues/20)
![US 04.04.01](https://user-images.githubusercontent.com/84103219/195942963-d7c512f5-29d6-41b0-a3bc-238383afb306.png)

[[US 04.05.01](https://github.com/CMPUT301F22T02/well-fed/issues/21)](https://github.com/CMPUT301F22T02/well-fed/issues/21)
![US 04.05.01](https://user-images.githubusercontent.com/84103219/195943001-1916765d-7932-4780-a330-1b8621c95cd4.png)