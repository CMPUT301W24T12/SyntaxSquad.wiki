CRC Cards for Final Project

# RoleChooseActivity
| Responsibilities  | Collaborators |
| ----------------- | ------------- |
| Display UI for choosing the user role (organizer, admin, attendee). | Attendee |
| Set up click listeners for role selection. | Administrator |
| Start activites based on the rle chosen by the user |EventFragment|
||Event|

# Attendee
### AttendeeStartActivity
| Responsibilities  | Collaborators |
| ----------------- | ------------- |
| Display the main UI for attendees | Attendee |
| Initializes and manages the ViewModel for the attendees and their respective details | AttendeeEventFragment |
| Responsible for generating a RandomID for the Attendee  | AttendeeItemViewModel |
| Handles the creation and the replacement of the fragments | AttendeeEventFragment |

### AttendeeEventFragment 
| Responsibilities  | Collaborators |
| ----------------- | ------------- |
| Display UI for an event fragment for attendees | Attendee |
| Inflate the layout for the event fragment | AttendeeItemViewModel |
| Handle different scenarios based on the event ID | AttendeeEditActivity |

### AttendeeItemViewModel
| Responsibilities  | Collaborators |
| ----------------- | ------------- |
| Store and manage the event ID for attendees using a ViewModel | AttendeeEditActivity|
| Provide methods to set and retrieve the event ID | AttendeeStartActivity |

### AttendeeProfileFragment 
| Responsibilities  | Collaborators |
| ----------------- | ------------- |
| Display UI for the attendee profile fragment | AttendeeEditActivity |
| Handle user interactions for editing and saving attendee information. | AttendeeActivity |
| Manage the event and organizer IDs (event, organizer) | AttendeeActivity |
| Manage the event and organizer IDs (event, organizer) | AttendeeItemViewModel|
| Set and retrieve items in the ViewModel based on UI interactions. | AttendeeEventFragment|

### AttendeeQRFragment 
| Responsibilities  | Collaborators |
| ----------------- | ------------- |
| Display UI for the QR code scanning fragment for attendees | Attendee|
| Initiate the QR code scanning process | AttendeeEventFragment|
| Handle the result of the QR code scanning process | AttendeeItemViewModel |
| Set the event and organizer in the AttendeeItemViewModel (sendDataToModel) | AttendeeProfileFragment |
| Set up and configure the start QR scanner button (btnScanQR) | AttendeeStartActivity |


### Attendee
| Responsibilities  | Collaborators |
| ----------------- | ------------- |
| Represent an attendee with attributes like name, phone, email, and event ID. | AttendeeEventFragment | 
| Keeps Attendee Profile picture | AttendeeQRFragment |
| Keeps event ids | AttendeeItemViewModel |
| Keeps attendee id | AttendeeStartActivity |
| Provide getter methods to retrieve attendee information | AttendeeProfileFragment |
| Provides methods to access and modify the attendee's information |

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
