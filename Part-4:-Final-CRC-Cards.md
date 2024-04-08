CRC Cards for Final Project

# App
### RoleChooseActivity
| Responsibilities  | Collaborators |
| ----------------- | ------------- |
| Display UI for choosing the user role (organizer, admin, attendee). | Attendee |
| Set up click listeners for role selection. | EventListFragment |
| Start activities based on the role chosen by the user | EventListFragment |
| Get necessary permissions from the user | Event |
| Give Organizer information to EventListFragment | AppEventActivity |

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

### AddEventFragment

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

### OrganizerEventFrame
| Responsibilities  | Collaborators |
| ----------------- | ------------- |
| Display information about an event to the organizer | Event |
| Allow the organizer to view and edit event details such as title, description, body, and location | OrganizerQRCodeMaker |
| Provide functionality for the organizer to select and change the event image | ReuseQRCodeFragment|
| Generate and display a QR code for event check-in | EventListFragment |
| Allow the organizer to share the event QR code with other apps |
| Retrieve event data from Firestore database and update changes back to the database | |

### OrganizerNotificationFragment
| Responsibilities  | Collaborators |
| ----------------- | ------------- |
| Handle sending notification | OrganizerAttendeeListFragment |
| Retrieve message from the user to send | MyFirebaseMessagingService |

### OrganizerQRCodeMaker
| Responsibilities  | Collaborators |
| ----------------- | ------------- |
| Generate QR codes as bitmaps | Event |
| Set the content of the QR code | EventFragment |
| Handle encoding content into a QR code | EventListArrayAdapterReuseQRCode |
| Handle errors that may occur during QR code generation | |
| Inflate the layout for the QR code fragment | |

### OrganizerWarningDialog
| Responsibilities  | Collaborators |
| ----------------- | ------------- |
| Display a dialog fragment for organizers to choose between using an existing QR code or generating a new one | Event |
| Handle button clicks for selecting an existing QR code or generating a new one | EventFragment |
| Initiate the intent to reuse an existing QR code | OrganizerQRCodeMaker |
| Ensure that the dialog is not cancelable by touching outside | |
| Inflate the layout for the QR code fragment | |

### ReuseQRCodeFragment

| Responsibilities  | Collaborators |
| ----------------- | ------------- |
| Display a fragment containing a list of events that an organizer can choose from to reuse a QR code | ReuseQRCodeFragment |
| Retrieve the list of events associated with the organizer from Firestore | OrganizerQRCodeMaker |
| Handle the case when there is no data available to display | OrganizerWarningDialog |
| Ensure that the dialog is not cancelable by touching outside | |
| Inflate the layout for the QR code fragment | |

### EventListArrayAdapterReuseQRCode

| Responsibilities  | Collaborators |
| ----------------- | ------------- |
| Display event names and descriptions | Event |
| Prompt the user with a warning dialog before proceeding with reusing a QR code | OrganizerWarningDialog |
| Handle the case when there is no data available to display | OrganizerQRCodeMaker |
| Helps inthe QR code for a specific event | OrganizerWarningDialog |



### PhoneInfoUtil
| Responsibilities  | Collaborators |
| ----------------- | ------------- |
| Retrieve device information such as ICCID, IMSI, and IMEI | Attendee |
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

### EventProfile
| Responsibilities  | Collaborators |
| ----------------- | ------------- |                                                       
| Display the profile of an event | Event|            

### EventEditorActivity
| Responsibilities  | Collaborators |
| ----------------- | ------------- | 
|Display individual event’s information |AppData|                     
|Communicate with Firestore for fetching and manipulation of event details |AppEventAdapter|   

### AdminAttendeeListArrayAdapter 
| Responsibilities  | Collaborators |
| ----------------- | ------------- |
| Collaborates with the AdminAttendeeView activity to present and manage the display of attendee data | AdminAttendeeView |
| Initialize and manage interactions with the Firebase Firestore database (appDb) | Attendee |
| Handle click events on attendee names to open the edit profile activity | AppEventActivity |

### AdminAttendeeView 
| Responsibilities  | Collaborators |
| ----------------- | ------------- |
| Handle Firebase Firestore queries to retrieve attendee information| Attendee |
| Initialize views and set up event listeners in the activity lifecycle methods | AdminAttendeeListArrayAdapter |
| Manage data flow between the activity and adapter for attendee list display | AppEventActivity |


### EditProfileActivity  
| Responsibilities  | Collaborators |
| ----------------- | ------------- |
| Display details of events for administration | AdminAttendeeView |
| Generate unique identifiers for the device | Attendee |
| Load profile picture from Firebase Storage | AdminArrayAdapter  |
| Allow editing of images |  |
| Allow deletion of images |  |
| Allow browsing of images |  |
| Handle Firebase Firestore queries to retrieve attendee information | |

### DeviceInfoUtils  
| Responsibilities  | Collaborators |
| ----------------- | ------------- |
| Retrieve device information such as ICCID, IMSI, and IMEI. | AdminAttendeeView |
| Generate unique identifiers for the device's SIM card and the device itself | RoleChooseActivity |
| Handle permission checks for accessing device information | AdminArrayAdapter |

### MockActivity
| Responsibilities  | Collaborators |
| ----------------- | ------------- |
| Serve as a base class for activities that use the support library action bar features | AdminAttendeeListArrayAdapterTest |


