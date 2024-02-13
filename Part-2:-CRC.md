### Attendee
## AttendeeActivity
| Responsibilities  | Collaborators |
| ----------------- | ------------- |
Responsibilities:
| Displays the Event page image and description | AttendeeEditActivity|
| Displays the user which page they are on. Either Profile or event page. | Attendee|
| Displays a button to edit ones profile profile picture | AttendeeStorageController|
| Displays a button to edit ones profile profile contact information||
| Displays the QR Scanner page in order to check into event ||

## AttendeeEditActivity
| Responsibilities  | Collaborators |
| ----------------- | ------------- |
Responsibilities:
| Displays the profile image received from ProfileImage | AttendeeStorageController|
| Displays user contact information received from AtenddeeCList | Attendee|
| Allow editing or deletion of the contact information displayed| |
| Allow editing or deletion of the profile Picture displayed (and generates a random image upon deletion) | 
| Validate any edits made to an profile values| 
| Confirmed information is sent to AttendeeStorageController |

##AttendeeStorageActivity
| Responsibilities  | Collaborators |
| ----------------- | ------------- |
Responsibilities:
| Displays the Profile page image and description | AttendeeEditActivity|
| Displays the Event page image and description | AttendeeActivity|
| | Attendee|

## AttendeeStorageController
| Responsibilities  | Collaborators |
| ----------------- | ------------- |
Responsibilities:
| Store AttendeeCList which contains contact information of the user | AttendeeEditActivity|
| Get and keeps the most values from AttendeeCList | AttendeeActivity|
| Get the most current information of the Event image from AttendeeDB based on check in QR code| Attendee|
| Get the most current information of the User Profile from AttendeeDB||
| Get the most current information of the Event description from AttendeeDB based on check in QR code||
| Tell Attendee class to update its values||
| Send a check in location about check in location made in AttendeeActivity||
| Tell AttendeeDB about changes made in AttendeeActivity||
| Tell AttendeeDB about changes made in AttendeeEditActivity||

## AttendeeDB
| Responsibilities  | Collaborators |
| ----------------- | ------------- |
Responsibilities:
| Creates a new User with random Profile pic and empty contact information | AttendeeEditActivity|
| Update values of a user in AttendeeCList and Profile pic | Attendee|
| Read values from Firebase database |

##AttendeeDBConnector
| Responsibilities  | Collaborators |
| ----------------- | ------------- |
Responsibilities:
| Connects Firebase Firestore database | AttendeeDB|

## Attendee
| Responsibilities  | Collaborators |
| ----------------- | ------------- |
Responsibilities:
| Keeps Attendee Contact Information (name, contact information, etc) | 
| Keeps Attendee Profile picture| 
| Keeps Geolocation of Attendee event check in | 

### Class: QRScanner
| Responsibilities  | Collaborators |
| ----------------- | ------------- |
| Scan event-specific QR codes for check-ins | Firebase Manager  |
| Provide quick and seamless check-in functionality | User |
| Generate a unique QR code for attendee check-ins (US 01.01.01)  |
| Allow reuse of existing QR codes for attendee check-ins (US 01.01.02)  |
| Share generated QR code image to other apps (US 01.06.01)  |
| Generate unique promotion QR codes linking to event description and poster (US 01.07.01)  |
| Allow attendees to quickly check into events by scanning provided QR codes (US 02.01.01)  |

###  Class: User
| Responsibilities  | Collaborators |
| ----------------- | ------------- |
| Manage user interaction within the app| FireBaseManager |
| Distinguish between organizers and attendees| Event |
| Allow attendees to upload profile pictures for a personalized experience|
| Handle app roles and permissions|
| Send notifications to all attendees through the app|
| Allow attendees to remove profile pictures if needed|
| Allow attendees to update information on their profile|
| Allow attendees to view event details and announcements within the app|
| Automatically generate profile pictures from profile name if no image uploaded|
| Enable attendees to use the app without logging in|
| Provide the option for users to enable or disable geolocation tracking for event verification|

### Class: Event
| Responsibilities  | Collaborators |
| ----------------- | ------------- |
| Store event details |FirebaseManager |
| Provide event-specific information for QR code generation and scanning |Event|
| Collaborate with FirebaseManager for attendee management |
| Collaborate with Organizer for event management functionalities |

### Class: FirebaseManager
| Responsibilities  | Collaborators |
| ----------------- | ------------- |
| Store event details | Administrator |
| Manage attendee lists | Organizer |
| Update real-time check-in status |
| Integrate with Firebase services |
| Provide lists and details |


### Class: Administrator
| Responsibilities  | Collaborators |
| ----------------- | ------------- |
| Remove events (US 04.01.01) | Event |
| Remove profiles (US 04.02.01) | User |
| Remove images (US 04.03.01) |
| Browse events (US 04.04.01) |
| Browse profiles (US 04.05.01) |
| Browse images (US 04.06.01) | |

### Class: ImageUploader
| Responsibilities  | Collaborators |
| ----------------- | ------------- |
| Allow organizers to upload event posters | Administrator |
| Enable attendees to upload profile pictures for personalization | User |
| Upload event poster to provide visual information to attendees | Event |

### Class: GeolocationManager
| Responsibilities  | Collaborators |
| ----------------- | ----------------- |
| Retrieve the current device location. | User |
| Store and manage location data securely. | FirebaseManager |
| Provide methods to enable or disable geolocation tracking. | LocationPermissionManager |
| Provide notifications or alerts related to geolocation tracking. | 


### Class: LocationPermissionManager
| Responsibilities  | Collaborators |
| ----------------- | ----------------- |
| Manage permissions related to accessing device location services. | GeolocationManager |
| Request and handle user consent for accessing location data. |
| Ensure compliance with platform-specific location permission requirements. |

### Class: MapView

| Responsibilities  | Collaborators |
| ----------------- | ----------------- |
| Display a visual representation of the user's current location and nearby events on a map interface.  | GeolocationManager  | 
| Communicate with the GeolocationManager to retrieve location data for display. | FirebaseManager  | 
| Allow users to interact with the map (e.g., zoom, pan) to explore nearby events. | Event | 

### Class: QRCodeMaker
| Responsibilities  | Collaborators |
| ----------------- | ------------- |
| Generate a unique QR code for attendee check-ins | Organizer |
| Share generated QR code image to other apps |
| Generate unique promotion QR codes linking to event description and poster |



