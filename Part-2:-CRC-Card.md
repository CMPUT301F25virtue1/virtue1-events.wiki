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


# Organizer Event Actions
## NotificationsScreen
| Responsibilities                                                           | Collaborators       |
| -------------------------------------------------------------------------- | ------------------- |
| Display a list of notifications related to organized and attended events | OrganizerEventPage, UserEventPage | 
| Show updates such as new entrants, event cancellations, or reminders | OrganizerEventPage |
| Enable navigation back to the organizer dashboard or home screen | OrganizerEventPage, ExploreEventsScreen |
| Provide access to detailed event pages from corresponding notifications | UserEventPage |
| Display visual indicators for unread notifications | OrganizerEventPage |

## MyEventsScreen
| Responsibilities                                                           | Collaborators       |
| -------------------------------------------------------------------------- | ------------------- |
| Display a list of events the user has organized or registered for | ExploreEventsScreen, UserEventPage |
| Separate events into categories such as “Organized” and “Joined” | OrganizerEventPage, UserEventPage |
| Allow users to view event details or manage their participation | UserEventPage, OrganizerEventPage |
| Provide navigation to edit or delete organized events | EditEventPage, OrganizerEventPage |
| Enable users to navigate to the “Add Event” page to organize new events | AddEventPage |
| Include bottom navigation bar to access Profile, Settings, and Explore screens | ProfileScreen, SettingsScreen, ExploreEventsScreen |

## CustomNotificationPage
| Responsibilities                                                           | Collaborators       |
| -------------------------------------------------------------------------- | ------------------- |
| Allow organizers to create and send custom notifications to event participants | OrganizerEventPage, MyEventsScreen |
| Provide text input fields for writing messages or announcements | OrganizerEventPage |
| 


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
# User Event Actions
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
| Display editable user information such as name, email, and profile picture | ProfileScreen|
| Allow users to update their profile details and save changes | SettingsScreen, (Database-not sure) |
| Validate and save updated profile information | ProfileScreen, SettingsScreen |
| Provide a “Save” or “Update” button that returns user to their profile page | ProfileScreen
| Include a navigation option (back button or menu) to return to ProfileScreen | ProfileScreen |


# Setting Action
| Responsibilities                                                           | Collaborators       |
| -------------------------------------------------------------------------- | ------------------- |
| Display app settings and user preferences such as notifications, theme, and privacy options | ProfileScreen, ExploreEventsScreen |
| Provide access to account management actions (logout, delete account) | StartupScreen |
| Enable navigation to Profile or Explore Events screens through bottom navigation | ProfileScreen, ExploreEventsScreen |
Save any updated settings preferences | (Database-not sure) |


# Admin Action
## SettingsScreen
| Responsibilities                                                           | Collaborators       |
| -------------------------------------------------------------------------- | ------------------- |
| Provide access to administrative tools and settings                        |                     |                                                    | Display options to view analytics, manage users, or approve events         |                     |
| Allow navigation to Admin Panel                                            |                     |
## AdminPage
| Responsibilities                                                           | Collaborators       |
| -------------------------------------------------------------------------- | ------------------- |

 
 



