# Startup Screen Actions
## StartingScreen
| Responsibilities                                                           | Collaborators       |
| -------------------------------------------------------------------------- | ------------------- |
| User can click Login to go to the page where they can organize events      |NotificationScreen |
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
| Handle event filtering| FilterDialogFragment |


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
| Separate events into categories such as “Organized” and “Register” | OrganizerEventPage, UserEventPage |
| Allow users to view event details or manage their participation | UserEventPage, OrganizerEventPage |
| Provide navigation to edit or delete organized events | EditEventPage, OrganizerEventPage |
| Enable users to navigate to the “Add Event” page to organize new events | AddEventPage |
| Include bottom navigation bar to access Profile, Settings, and Explore screens | ProfileScreen, SettingsScreen, ExploreEventsScreen |

## CustomNotificationPage
| Responsibilities                                                           | Collaborators       |
| -------------------------------------------------------------------------- | ------------------- |
| Allow organizers to create and send custom notifications to event participants | OrganizerEventPage, MyEventsScreen |
| Provide text input fields for writing messages or announcements | OrganizerEventPage |
| Integrate with event selection to choose recipient groups | MyEventsScreen |
| Navigate back to OrganizerEventPage after sending notifications | OrganizerEventPage |


## EditEventPage
| Responsibilities                                                           | Collaborators       |
| -------------------------------------------------------------------------- | ------------------- |
| Display event editing interface for existing events (update title, poster, date, time, capacity) | OrganizerEventPage, AddEventPage |
| Enable uploading or changing event posters |
| Allow editing of event description, rules, and location | 
| Validate user inputs before saving |
| Save modified event data and update event list in MyEventsScreen | MyEventsScreen, EventDatabaseHandler |
| Navigate back to MyEventsScreen after successful edit | MyEventsScreen |

## OrganizerEventPage
| Responsibilities                                                           | Collaborators       |
| -------------------------------------------------------------------------- | ------------------- |
| Display all information about the organizer’s event, including entrants, statistics, and notifications | MyEventsScreen |
| Provide access to “Entrants” tab to view registered participants (Invited, Signed Up, Cancelled) | EventDatabaseHandler |
| Allow organizers to sample entrants when event capacity is reached | **EventDatabaseHandler** |
| Display system message when sampling is unavailable (e.g., before registration deadline) | EventDatabaseHandler |
| Allow organizers to send notifications to all or selected entrants (Invited/Signed Up/Cancelled) | EventDatabaseHandler, NotificationsScreen |
| Enable navigation to EditEventPage or OrganizerLocationPage for event management | EditEventPage, OrganizerLocationPage |
| Display event poster and details using the Poster UI element | AddEventPage |
| Allow viewing of generated event QR code for sharing | QRCodeDialogFragment |
| Provide navigation back to MyEventsScreen | MyEventsScreen |

## Location
| Responsibilities                                                           | Collaborators       |
| -------------------------------------------------------------------------- | ------------------- |
| Display map visualization of entrants’ locations for a specific event | OrganizerEventPage, EventDatabaseHandler |
| Retrieve real-time or most recent entrant location data from the database | EventDatabaseHandler |
| Show participant markers or indicators on the map | OrganizerEventPage |
| Provide navigation back to OrganizerEventPage after viewing locations | OrganizerEventPage |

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
| Display selected event’s details (name, description, poster, capacity)     | ExploreEventsScreen, EventDatabaseHandler |
| Allow users to join waitlist for the event                                 | EventDatabaseHandler |
| Show uploaded event poster                                                 | ExploreEventsScreen, EventDatabaseHandler |
| Navigate back to Explore Events or forward to Poster view                  | ExploreEventsScreen, AddEventPage |

## AddEventPage
| Responsibilities                                                           | Collaborators       |
| -------------------------------------------------------------------------- | ------------------- |
| Allow user to create or edit event information                             | ExploreEventsScreen, EventDatabaseHandler |
| Enable users to upload or edit event poster                                | EventDatabaseHandler |
| Capture event details such as name, capacity, location, time, and description | EventDatabaseHandler |
| Save and post new event                                                    | ExploreEventsScreen, EventDatabaseHandler |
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
| Allow users to update their profile details and save changes | SettingsScreen, UserDatabaseHandler |
| Validate and save updated profile information | ProfileScreen, SettingsScreen |
| Provide a “Save” or “Update” button that returns user to their profile page | ProfileScreen
| Include a navigation option (back button or menu) to return to ProfileScreen | ProfileScreen |



# Setting Action
| Responsibilities                                                           | Collaborators       |
| -------------------------------------------------------------------------- | ------------------- |
| Display app settings and user preferences such as notifications, theme, and privacy options | ProfileScreen, ExploreEventsScreen |
| Provide access to account management actions (logout, delete account) | StartupScreen |
| Display Lottery System Guidelines section (embedded informational panel) | GuidelinesDialogFragment |
| Provide Delete Profile action and navigate to confirmation screen before permanent deletion | StartupScreen |
| Handle “Yes, Delete” and “No, Go Back” buttons for safe account management | StartupScreen |
| Enable navigation to Profile or Explore Events screens through bottom navigation(Profile, Events, Notifications, Settings) | ProfileScreen, ExploreEventsScreen, NotificationsScreen |
Save any updated settings preferences | UserDatabaseHandler |


# Admin Action
## SettingsScreen
| Responsibilities                                                           | Collaborators       |
| -------------------------------------------------------------------------- | ------------------- |
| Provide access to administrative tools and settings                        |AdminPage|                                                    
| Display options to view analytics, manage users, or approve events         |                     |
| Allow navigation between regular user settings and administrative functions | AdminPage, StartupScreen |
| Display admin-specific notifications or system messages | NotificationScreen |

## AdminPage
| Responsibilities                                                           | Collaborators       |
| -------------------------------------------------------------------------- | ------------------- |
| Display administrative dashboard with panels for Logs, Images, and Profiles | SettingsScreen |
| Enable administrators to view, review, and manage user-generated content | UserDatabase, EventDatabase |
| Provide navigation back to Settings or Home | SettingsScreen, StartupScreen |

# Database Actions
## User
| Responsibilities                                                           | Collaborators       |
| -------------------------------------------------------------------------- | ------------------- |
| Store user attributes such as name, email, role (user/organizer/admin), and preferences | UserDatabaseHandler |
| Manage user state (logged in, logged out) | StartupScreen, SettingsScreen |
| Serve as a data model for event participation and notifications | Event |

## Event
| Responsibilities                                                           | Collaborators       |
| -------------------------------------------------------------------------- | ------------------- |
| Represent event attributes such as name, date, capacity, description, location, and poster | EventDatabaseHandler |
| Maintain lists of participants, waitlisted users, and organizers | User |
| Provide methods for registration, sampling (lottery), and cancellation | OrganizerEventPage, UserEventPage | 
| Validate and format event data for display | ExploreEventsScreen, MyEventsScreen |

## UserDatabase
| Responsibilities                                                           | Collaborators       |
| -------------------------------------------------------------------------- | ------------------- |
| Define schema and structure of the User table (columns, keys, indices) | UserDatabaseHandler |

## EventDatabase
| Responsibilities                                                           | Collaborators       |
| -------------------------------------------------------------------------- | ------------------- |
| Define schema and structure of the Event table | EventDatabaseHandler |
| Handle creation, upgrade, and deletion of event-related records |
| Manage relationships between Event and User (organizers and participants) | UserDatabase, EventDatabaseHandler |

## UserDatabaseHandler
| Responsibilities                                                           | Collaborators       |
| -------------------------------------------------------------------------- | ------------------- |
| Perform CRUD operations on User data (create, read, update, delete) | EditProfilePage, ProfileScreen, SettingsScreen, UserDatabase |
| Retrieve user profiles during login | ProfileScreen |
| Update user preferences such as notifications and privacy settings | SettingsScreen |
| Handle user authentication and link user IDs to events | EventDatabaseHandler, LoginScreen |
| Ensure synchronization between user profiles and event participation data | EventDatabaseHandler |


## EventDatabaseHandler
| Responsibilities                                                           | Collaborators       |
| -------------------------------------------------------------------------- | ------------------- | 
| Perform CRUD operations on event data | EditEventPage, MyEventsScreen, AddEventPage, EventDatabase |
| Retrieve event lists for ExploreEventsScreen and MyEventsScreen | ExploreEventsScreen, MyEventsScreen |
| Update participant data, waitlist status, and lottery results | OrganizerEventPage |
| Provide event details to UI screens when requested | EditEventPage, OrganizerEventPage | 
| Handle saving and retrieving event location details | Location |


# Dialog Fragments
## QRCodeDialogFragment
| Responsibilities                                                           | Collaborators       |
| -------------------------------------------------------------------------- | ------------------- | 
| Generate and display a QR code for an event | OrganizerEventPage, AddEventPage |
| Use event details (ID, name) to encode in QR format | EventDatabaseHandler |
| Close and return control to OrganizerEventPage | OrganizerEventPage |

## FilterDialogFragment
| Responsibilities                                                           | Collaborators       |
| -------------------------------------------------------------------------- | ------------------- | 
| Provide filter and sorting options for events in ExploreEventsScreen | ExploreEventsScreen |
| Allow users to filter by date, category, location, or availability | EventDatabaseHandler | 
| Apply selected filters and refresh event list view | ExploreEventsScreen |

## GuidelinesDialogFragment 
| Responsibilities                                                           | Collaborators       |
| -------------------------------------------------------------------------- | ------------------- | 
| Display Lottery System Guidelines or app usage rules | SettingsScreen |
| Allow user to close or acknowledge guidelines | SettingsScreen |