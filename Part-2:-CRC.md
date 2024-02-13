# Attendee
## AttendeeActivity
| Responsibilities  | Collaborators |
| ----------------- | ------------- |
| Displays the Event page image and description | AttendeeEditActivity|
| Displays the user which page they are on. Either Profile or event page. | Attendee|
| Displays a button to edit ones profile profile picture | AttendeeStorageController|
| Displays a button to edit ones profile profile contact information||
| Displays the QR Scanner page in order to check into event ||

## AttendeeEditActivity
| Responsibilities  | Collaborators |
| ----------------- | ------------- |
| Displays the profile image received from ProfileImage | AttendeeStorageController|
| Displays user contact information received from AtenddeeCList | Attendee|
| Allow editing or deletion of the contact information displayed| |
| Allow editing or deletion of the profile Picture displayed (and generates a random image upon deletion) | 
| Validate any edits made to an profile values| 
| Confirmed information is sent to AttendeeStorageController |

##AttendeeStorageActivity
| Responsibilities  | Collaborators |
| ----------------- | ------------- |
| Displays the Profile page image and description | AttendeeEditActivity|
| Displays the Event page image and description | AttendeeActivity|
| | Attendee|

## AttendeeStorageController
| Responsibilities  | Collaborators |
| ----------------- | ------------- |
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
| Creates a new User with random Profile pic and empty contact information | AttendeeEditActivity|
| Update values of a user in AttendeeCList and Profile pic | Attendee|
| Read values from Firebase database |

## AttendeeDBConnector
| Responsibilities  | Collaborators |
| ----------------- | ------------- |
| Connects Firebase Firestore database | AttendeeDB|

## Attendee
| Responsibilities  | Collaborators |
| ----------------- | ------------- |
| Keeps Attendee Contact Information (name, contact information, etc) | 
| Keeps Attendee Profile picture| 
| Keeps Geolocation of Attendee event check in | 

