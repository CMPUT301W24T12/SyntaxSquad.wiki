CRC Cards for Final Project

# RoleChooseActivity
| Responsibilities  | Collaborators |
| ----------------- | ------------- |
| Display UI for choosing the user role (organizer, admin, attendee). | Attendee |
| Set up click listeners for role selection. | Administrator |
| Start activities based on the role chosen by the user |EventFragment|
||Event|

# Attendee
### AttendeeStartActivity
| Responsibilities  | Collaborators |
| ----------------- | ------------- |
| Set up bottom navigation for switching between fragments | FragmentManager |
| Generate a unique attendee ID when the activity starts | AttendeeProfileFragment |
| Save and load attendee information to and from a file | AttendeeQRFragment |
| Replace fragments based on user navigation | AttendeeEventFragment|

### AttendeeEventFragment 
| Responsibilities  | Collaborators |
| ----------------- | ------------- |
| Display UI for an event fragment for attendees | AttendeeAppData |
| Fetch event data from Firebase and populate the list | FirebaseStorage |
| Handle navigation to other activities upon user interaction | FirebaseFirestore|

### AttendeeItemViewModel
| Responsibilities  | Collaborators |
| ----------------- | ------------- |
| Store and manage the event ID for attendees using a ViewModel | AttendeeEditActivity|
| Provide getter and setter methods for accessing and modifying attendee information | AttendeeStartActivity |
| | QRFragment |
| | ProfileFragment |
| | AttendeeProfileFragment |

### AttendeeProfileFragment 
| Responsibilities  | Collaborators |
| ----------------- | ------------- |
| Display UI for the attendee profile fragment | RoleChooseActivity |
| Handle user interactions for editing and saving attendee information. | FirebaseFirestore |
| Handle image selection and deletion for the attendee profile | FirebaseStorage |
| Manage the event and organizer IDs (event, organizer) | MediaStore |
| Set and retrieve items in the ViewModel based on UI interactions. | Picasso|
| Handle location updates and permission requests | LocationManager |

### AttendeeQRFragment 
| Responsibilities  | Collaborators |
| ----------------- | ------------- |
| Display UI for the QR code scanning fragment for attendees | AttendeeItemViewModel |
| Initiate the QR code scanning process | AttendeeEventFragment|
| Handle the result of the QR code scanning process | IntentIntegrator |
| Set the event and organizer in the AttendeeItemViewModel (sendDataToModel) | AttendeeProfileFragment |
| Check in the attendee for the event based on Firebase data | AttendeeStartActivity |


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


### AttendeeAppData
| Responsibilities  | Collaborators |
| ----------------- | ------------- |
| Display detailed information about a specific event for an attendee | AttendeeAppData | 
| Allow attendees to toggle their attendance status for the event | FirebaseStorage |
| Update UI based on attendee's attendance status | Event |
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
| Display a list of events. | EventFragment |
| Retrieve event data from Firestore and display details | Event |
| Handle user interactions, such as viewing attendees | QRFragment |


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
