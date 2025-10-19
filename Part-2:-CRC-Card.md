# Startup Screen Actions
## StartingScreen
| Responsibilities                                                           | Collaborators       |
| -------------------------------------------------------------------------- | ------------------- |
| User can click Login to go to the page where they can organize events      | ExploreEventsScreen |
| User can click Sign Up for users who just downloaded the app               | SignUpScreen        |

## ExploreEventsScreen
| Responsibilities                                                           | Collaborators       |
| -------------------------------------------------------------------------- | ------------------- |
| Show event details (name, image/poster, capacity, status)                  | UserEventPage       |
| Display a scrollable list of available events                              | UserEventPage       |
| Allow users to select an event to view more information                    | UserEventPage       |
| Allow users to organize a new event by clicking “Organize an Event”        | AddEventPage        |
| Provide bottom navigation bar to access Profile, Settings, and other screens | ProfileScreen, SettingsScreen, HomeScreen |
| Display participant counts for each event                                  |                     |
| Handle event filtering (future feature, not implemented yet)               |                     |


# Organizer Event Actions (I feel like we dont need all this but lmk)
## NotificationsScreen
| Responsibilities                                                           | Collaborators       |
| -------------------------------------------------------------------------- | ------------------- |

## MyEventsScreen
| Responsibilities                                                           | Collaborators       |
| -------------------------------------------------------------------------- | ------------------- |
|                                                                            |                     |

## EditEventPage
| Responsibilities                                                           | Collaborators       |
| -------------------------------------------------------------------------- | ------------------- |
|                                                                            |                     |

## OrganizerEventPage
| Responsibilities                                                           | Collaborators       |
| -------------------------------------------------------------------------- | ------------------- |
|                                                                            |                     |

## Location
| Responsibilities                                                           | Collaborators       |
| -------------------------------------------------------------------------- | ------------------- |
|                                                                            |                     |
# Explore Events Screen
## ExploreEventsScreen
| Responsibilities                                                           | Collaborators       |
| -------------------------------------------------------------------------- | ------------------- |
| Display list of available events                                           | UserEventPage       |                                               | Allow user to select and view specific event details                       | UserEventPage       |
| Navigate to “Add Event Page” when organizing a new event                   | AddEventPage        |
| Show event details such as name, image, and participant count              | UserEventPage       |
| Provide bottom navigation bar to access other screens                      | Profile, Settings, ExploreEvents Screen, MyEventsScreen |


## UserEventPage
| Responsibilities                                                           | Collaborators       |
| -------------------------------------------------------------------------- | ------------------- |
| Display selected event’s details (name, description, poster, capacity)     | ExploreEventsScreen |
| Allow users to join waitlist for the event                                 |                     |
| Show uploaded event poster                                                 |                     |
| Navigate back to Explore Events or forward to Poster view                  | ExporeEvents, AddEventPage |

## AddEventPage
| Responsibilities                                                           | Collaborators       |
| -------------------------------------------------------------------------- | ------------------- |
| Allow user to create or edit event information                             | ExploreEventsScreen |
| Enable users to upload or edit event poster                                |                     |
| Capture event details such as name, capacity, location, time, and description |                  |
| Save and post new event                                                    | ExploreEventsScreen |
| Navigate back to Explore Events after saving                               | ExploreEventsScreen |



# Profile Screen
## Profile
| Responsibilities                                                           | Collaborators       |
| -------------------------------------------------------------------------- | ------------------- |
| Display user profile information (name, contact info, profile picture)     | EditProfilePage     |
| Show event history with event details (name, status, participant count     | OrganizedEventPage  | 
| Allow user to navigate to Edit Profile Page by clicking “Edit Profile”     | EditProfilePage     | 
| Provide navigation bar access to other app sections                        | Settings, ExploreEvents Screen, MyEventsScreen |                                           

## EditProfilePage
| Responsibilities                                                           | Collaborators       |
| -------------------------------------------------------------------------- | ------------------- |
|                                                                            |                     |


# Setting Action
| Responsibilities                                                           | Collaborators       |
| -------------------------------------------------------------------------- | ------------------- |


# Admin Action
## SettingsScreen
| Responsibilities                                                           | Collaborators       |
| -------------------------------------------------------------------------- | ------------------- |
| Provide access to administrative tools and settings                        |                     |                                                    | Display options to view analytics, manage users, or approve events         |                     |
| Allow navigation to Admin Panel                                            |                     |
 



