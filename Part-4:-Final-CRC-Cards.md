CRC Cards for Final Project

# App
### RoleChooseActivity
| Responsibilities  | Collaborators |
| ----------------- | ------------- |
| Display UI for choosing the user role (organizer, admin, attendee). | Attendee |
| Set up click listeners for role selection. | Administrator |
| Start activities based on the role chosen by the user | EventListFragment |
| Get necessary permissions from the user | Event |
| Give Organizer information to EventListFragment |

### MyFirebaseMessagingService
| Responsibilities  | Collaborators |
| ----------------- | ------------- |
| Handle receiving notifications | OrganizerNotificationFragment |
| Give notification information to NotificationMaker | NotificationMaker | 
| Retrieve notification information from OrganizerNotificationFragment |

### NotificationMaker
| Responsibilities  | Collaborators |
| ----------------- | ------------- |
| Handle creating notifications | MyFirebaseMessagingService |
| Handle creating channels for notifications | 
| Retrieve notification information from MyFirebaseMessagingService |
| Handle displaying notification |

------------------------------------------------------------------

# Attendee
### AttendeeStartActivity
| Responsibilities  | Collaborators |
| ----------------- | ------------- |
| Set up bottom navigation for switching between fragments | FragmentManager|
| Generate a unique attendee ID when the activity starts | FragmentTransaction|
| Save and load attendee information to and from a file  | AttendeeQRFragment|
| Replace fragments based on user navigation | AttendeeEventFragment|
| AttendeeProfileFragment | |
| ViewModelProvider | |

### AttendeeEventFragment 
| Responsibilities  | Collaborators |
| ----------------- | ------------- |
| Display a list of events for the attendee | AttendeeAppData |
| Fetch event data from Firebase and populate the list | FirebaseStorage|
| Handle navigation to other activities upon user interaction | FirebaseFirestore|

### AttendeeItemViewModel
| Responsibilities  | Collaborators |
| ----------------- | ------------- |
| Store and manage the event ID for attendees using a ViewModel | QRFragment|
| Provide getter and setter methods for accessing and modifying attendee information | ProfileFragment|
| | EventFragment |
| | StartActivity |

### AttendeeProfileFragment 
| Responsibilities  | Collaborators |
| ----------------- | ------------- |
| Display attendee profile information | AttendeeItemViewModel |
| Allow editing and saving of attendee profile details | RoleChooseActivity |
| Handle image selection and deletion for the attendee profile | FirebaseFirestore |
| Manage the event and organizer IDs (event, organizer) | FirebaseStorage |
| Set and retrieve items in the ViewModel based on UI interactions. | MediaStore |
| Handle location updates and permission requests | AttendeeItemViewModel | 
| | Picasso |
| | LocationManager |

### AttendeeQRFragment 
| Responsibilities  | Collaborators |
| ----------------- | ------------- |
| Display a button to scan a QR code | IntentIntegrator |
| Handle QR code scanning and extract event and organizer IDs | AttendeeItemViewModel|
| Send event and organizer IDs to the view model for Firebase use | FirebaseFirestore|
| Set the event and organizer in the AttendeeItemViewModel  | AttendeeProfileFragment |
| Check in the attendee for the event based on Firebase data | FirebaseMessaging |


### AttendeeAppData
| Responsibilities  | Collaborators |
| ----------------- | ------------- |
| Manage lists of organizers, event names, event info, event IDs, max attendees, and entries attendees | | 
| Provide getter and setter methods for each list | |
| Provide methods to delete organizers, event names, event info, event IDs, and participant counts at specific indexes | |


### AttendeeEventAdapter 
| Responsibilities  | Collaborators |
| ----------------- | ------------- |
| Adapt event data to be displayed in a ListView for the AttendeeEventFragment | AttendeeAppData | 
| Handle button clicks for viewing event details | FirebaseStorage |
| Check if the attendee has entered the event | FirebaseFirestore |
| Update UI based on attendee's entry status | |


### AttendeeEventDetailsActivity 
| Responsibilities  | Collaborators |
| ----------------- | ------------- |
| Display detailed information about a specific event for an attendee | AttendeeAppData | 
| Allow attendees to toggle their attendance status for the event | FirebaseStorage |
| Update UI based on attendee's attendance status | Event |
| | FirebaseFirestore |

------------------------------------------------------------------

# Organizer
### Event
| Responsibilities  | Collaborators |
| ----------------- | ------------- |
| Represent an event with its attributes such as name, description, location, etc | EventListFragment |
| Retrieve event data from Firestore | Organizer |
| Generate and store QR code for the event. | EventFragment |

### EventFragment

| Responsibilities  | Collaborators |
| ----------------- | ------------- |
| Represent an event with its attributes such as name, description, location, etc | EventListFragment |
| Display the event and description| QRFragment |

### EventListFragment
| Responsibilities  | Collaborators |
| ----------------- | ------------- |
| Get the list of events from an organizer | EventListArrayAdapter |
| Retrieve event data from Firestore and display details | Event |
| Handle user interactions, such as creating new events | QRFragment |
| Give event and organizer info to OrganizerSignUpFragment | OrganizerSignUpFragment |

### EventListArrayAdapter
| Responsibilities  | Collaborators |
| ----------------- | ------------- |
| Display the list of events from an organizer | EventListFragment |
| Retrieve event data from EventListFragment and display details | OrganizerEventFrame |
| Handle user interactions, such as viewing attendees and event details | OrganizerSignUpFragment |
| Display the number of attendees signed up for the Event |
| Give event and organizer info to OrganizerEventFrame and OrganizerSignUpFragment |

### OrganizerSignUpFragment
| Responsibilities  | Collaborators |
| ----------------- | ------------- |
| Get the list of attendees signed up for an event | EventListArrayAdapter |
| Retrieve data from EventListArrayAdapter | OrganizerAttendeeListFragment |
| Retrieve data from Firebase to get Attendee info | OrganizerAttendeeListArrayAdapter |
| Give event and organizer info to OrganizerAttendeeListFragment and OrganizerAttendeeListArrayAdapter | OrganizerAttendeeProfileFragment |
| Give event, organizer and attendee info to OrganizerAttendeeProfileFragment |


### OrganizerAttendeeListFragment
| Responsibilities  | Collaborators |
| ----------------- | ------------- |
| Get the list of attendees checked into an event | EventListArrayAdapter |
| Retrieve data from EventListArrayAdapter | OrganizerSignUpFragment |
| Retrieve data from Firebase to get Attendee info | OrganizerAttendeeListArrayAdapter|
| Give event and organizer info to OrganizerAttendeeListArrayAdapter | OrganizerAttendeeProfileFragment |
| Handle user interactions and activities, such as sending notifications and setting milestones | OrganizerAttendeeProfileFragment |
| Give event, organizer and attendee info to OrganizerAttendeeProfileFragment |

### OrganizerAttendeeListArrayAdapter
| Responsibilities  | Collaborators |
| ----------------- | ------------- |
| Display the list of attendees checked in/signed up for an event | OrganizerAttendeeListFragment |
| Retrieve data from OrganizerAttendeeListFragment/OrganizerSignUpFragment | OrganizerSignUpFragment |
| Retrieve data from Firebase to get Attendee info |
| Display attendee profile pictures | 

### OrganizerAttendeeProfileFragment
| Responsibilities  | Collaborators |
| ----------------- | ------------- |
| Display attendee profile with their info | OrganizerAttendeeListFragment |
| Retrieve data from OrganizerAttendeeListFragment/OrganizerSignUpFragment | OrganizerSignUpFragment |
| Retrieve data from Firebase to get Attendee info |
| Display attendee profile pictures | 
| Display and handle the number of times an Attendee checked in |

### OrganizerNotificationFragment
| Responsibilities  | Collaborators |
| ----------------- | ------------- |
| Handle sending notification | OrganizerAttendeeListFragment |
| Retrieve message from the user to send | MyFirebaseMessagingService |

### QRFragment
| Responsibilities  | Collaborators |
| ----------------- | ------------- |
| Display UI for the QR code fragment. | EventFragment |
| Inflate the layout for the QR code fragment | Event |

### PhoneInfoUtils
| Responsibilities  | Collaborators |
| ----------------- | ------------- |
| Retrieve device information such as ICCID, IMSI, and IMEI.
| Attendee |
| Generate unique identifiers for the device |  |

-----------------------------------------------------------------

# Administrator

### AppData 
| Responsibilities  | Collaborators |
| ----------------- | ------------- |
|Store information related to events in the application.|AppEventAdapter|
|Allows manipulation of event data|AppEventActivity|
|Allow retrieval of the event data|EditProfileActivity|
||EventEditorActivityAdminAttendeeView|
||AdminAttendeeListArrayAdapter|

### AppEventAdapter
| Responsibilities  | Collaborators |
| ----------------- | ------------- |
|Update adapters data||      
|Takes assistance from AppData to access information||         
|Create and populate views for the ListView  by displaying event info|AppData |
|Allow navigation to allow access individual event details|EventEditorActivity|


### AppEventActivity
| Responsibilities  | Collaborators |
| ----------------- | ------------- |                                                       
|Initialize UI elements, set listeners for buttons|AppData |            
|Using AppEventAdapter, displays a list of events for the administrator|AppEventAdapter|               


### EventEditorActivity
| Responsibilities  | Collaborators |
| ----------------- | ------------- | 
|Display individual event’s information |AppData|                     
|Communicate with Firestore for fetching and manipulation of event details |AppEventAdapter|   

### DO FROM HERE


### AdminArrayAdapter  
| Responsibilities  | Collaborators |
| ----------------- | ------------- |
| Display the list of events and the description | AdminEventView |
| Inflate the layout for each item in the ListView | Administrator |
| Set the event name in the TextView of each item | Event |

### AdminAttendeeListArrayAdapter 
| Responsibilities  | Collaborators |
| ----------------- | ------------- |
| Collaborates with the AdminAttendeeView activity to present and manage the display of attendee data | AdminAttendeeView |
| Initialize and manage interactions with the Firebase Firestore database (appDb) | Attendee |

### AdminAttendeeView 
| Responsibilities  | Collaborators |
| ----------------- | ------------- |
| Set up the layout and UI elements to display the list of attendees attending a particular event. | Attendee |
| Enables interactions with attendee data based on administrator needs. | AdminAttendeeListArrayAdapter |


### AdminEventView  
| Responsibilities  | Collaborators |
| ----------------- | ------------- |
| Display details of events for administration | Administrator |
| Generate unique identifiers for the device. | Event |
| Allow editing of images | AdminArrayAdapter |
| Allow deletion of images | AdminAttendeeView |


### DeviceInfoUtils
| Responsibilities  | Collaborators |
| ----------------- | ------------- |
| Retrieve device information such as ICCID, IMSI, and IMEI.
| Attendee |
| Generate unique identifiers for the device |  |

### EditProfile
| Responsibilities  | Collaborators |
| ----------------- | ------------- |
| Display UI for editing user profile details | AdministratorController |
| Adds the profile to the Firebase Firestore database | AdministrationDBCollector|

### Administrator
| Responsibilities  | Collaborators |
| ----------------- | ------------- |
| Keeps the event data and the description | EditProfile |
| Keeps the information of the organizers | Events |
| Keeps the profile picture of the user | AdminAttendeeView |
| Keeps the image data of the user | AdminEventView |

