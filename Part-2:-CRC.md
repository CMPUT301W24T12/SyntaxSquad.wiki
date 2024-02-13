# Attendee
### AttendeeActivity
| Responsibilities  | Collaborators |
| ----------------- | ------------- |
| Displays the Event page image and description | AttendeeEditActivity|
| Displays the user which page they are on. Either Profile or event page. | Attendee|
| Displays a button to edit ones profile profile picture | AttendeeStorageController|
| Displays a button to edit ones profile profile contact information||
| Displays the QR Scanner page in order to check into event ||
| Displays Toggle for Geolocation in order to check into event ||

### AttendeeEditActivity
| Responsibilities  | Collaborators |
| ----------------- | ------------- |
| Displays the profile image received from ProfileImage | AttendeeStorageController|
| Displays user contact information received from AttendeeCList | Attendee|
| Allow editing or deletion of the contact information displayed| Image |
| Allow editing or deletion of the profile Picture displayed (and generates a random image upon deletion) | 
| Validate any edits made to an profile values| 
| Toggle Location on or off| 
| Confirmed information is sent to AttendeeStorageController |

### AttendeeStorageActivity
| Responsibilities  | Collaborators |
| ----------------- | ------------- |
| Displays the Profile page image and description | AttendeeEditActivity|
| Displays the Event page image and description | AttendeeActivity|
| Display toggle of Geo Location| Attendee|
| | Image |

### AttendeeStorageController
| Responsibilities  | Collaborators |
| ----------------- | ------------- |
| Store AttendeeCList which contains contact information of the user | AttendeeEditActivity|
| Get and keeps the most values from AttendeeCList | AttendeeActivity|
| Get the most current information of the Event image from AttendeeDB based on check in QR code| Attendee|
| Get the most current information of the User Profile from AttendeeDB||
| Get the most current information of the GeoLocation preference from AttendeeDB||
| Get the most current information of the GeoLocation ||
| Get the most current information of the Event description from AttendeeDB based on check in QR code||
| Tell Attendee class to update its values||
| Send a check in location about check in location made in AttendeeActivity||
| Tell AttendeeDB about changes made in AttendeeActivity||
| Tell AttendeeDB about changes made in AttendeeEditActivity||

### AttendeeDB
| Responsibilities  | Collaborators |
| ----------------- | ------------- |
| Creates a new User with random Profile pic and empty contact information | AttendeeEditActivity|
| Update values of a user in AttendeeCList and Profile pic | Attendee|
| Update geolocation and geolocation preference |
| Read values from Firebase database |

### AttendeeDBConnector
| Responsibilities  | Collaborators |
| ----------------- | ------------- |
| Connects Firebase Firestore database | AttendeeDB|

### Attendee
| Responsibilities  | Collaborators |
| ----------------- | ------------- |
| Keeps Attendee Contact Information (name, contact information, etc) | 
| Keeps Attendee Profile picture| 
| Keeps Geolocation of Attendee event check in | 
| Keeps event ids| 
| Keeps attendee id| 
------------------------------------------------------------------
# Organizer
### OrganizerActivity
| Responsibilities  | Collaborators |
| ----------------- | ------------- |
| Display a button that lets the user edit the organizer information in OrganizerEditActivity| OrganizerEditActivity|
| Display a button that lets the user edit the poster in OrganizerEditActivity | Organizer|
| Display the event and description| OrganizerStorageController |
| Display a list of attendees | Attendee | 
| Display a notification button that lets the organizer send information to Attendee | Image |
| Display a poster |
| Display a button to copy an existing event (with QR code information) |
| Display a the map of check in with a certain event |


### OrganizerEditActivity 
| Responsibilities  | Collaborators |
| ----------------- | ------------- |
| Display the profile image| Organizer|
| Display the event and description| OrganizerStorageController|
| Display a button to add a new event and generate a QR code for it| Image|
| Display a button to modify the profile| OrganzierQRCodeMaker |
| Display a notification text field to modify|
| Pop up a confirm dialog to confirm if the user wants to send the change to the OrganizerStorageController| |
| Display a button to send notifications to attendees | |

### OrganizerDB
| Responsibilities  | Collaborators |
| ----------------- | ------------- |
| Adds Organizer to DB | OrganizerStorageController|
| Update/Edit Organizer in DB |OrganizerStorageController |
| Read Organizer in DB|QRCodeMaker|
| Delete a Organizer in DB |
| Adds QR Code to DB | QRCodeMaker, OrganizerStorageController|
| Update/Edit QR Code in DB | OrganizerStorageController |
| Read QR Code in DB|
| Delete a QR Code in DB |


### OrganizerStorageController
| Responsibilities  | Collaborators |
| ----------------- | ------------- |
| Store a list of Organizers in DB | OrganizerAcitivity |
| Get and keeps the most current values of every Organizer in Organizer List | OrganizerDB |
| Remove Organizer from list |Organizer |
| Gets most current location information for every Organizer from DB | 
| Gets most current user name for every Organizer from DB |
| Gets most current user portrait for every Organizer from DB |
| Tell OrganizerDB about changes made in OrganizerActivity |
| Tell OrganizerDB about changes made in OrganizerEditActivity |
| Tell Organizer to update its values |

### OrganizerDBConnector
| Responsibilities  | Collaborators |
| ----------------- | ------------- |
| Connects to Firebase Firestore DB | OrganizerDB|

### OrganizerMapView
| Responsibilities  | Collaborators |
| ----------------- | ------------- |
| Display a map of all attendees’ GeoLocation| AttendeeStorageController|

### OrganizerNotificationSender
| Responsibilities  | Collaborators |
| ----------------- | ------------- |
| Display a button to send notification to all attendees in OrganizerEditActivity| AttendeeStorageController|

### OrganizerQRCodeMaker
| Responsibilities  | Collaborators |
| ----------------- | ------------- |
| Make a unique QR code for the event| |

### Organizer
| Responsibilities  | Collaborators |
| ----------------- | ------------- | 
| Keep the location information| |
| Keep the user name| |
| Keep the user portrait| |
-----------------------------------------------------
# Administrator
### AdministratorActivity  
| Responsibilities  | Collaborators |
| ----------------- | ------------- |
| Display the list of events and the description | AdministratorEditActivity |
| Allows to manage and remove profiles | AdministratorController |
| Allows to manage and remove images| Image |
| Allows to browse events | AdministratorDB |
| Allows to browse profiles | |
| Allows to browse images | |

### AdministratorEditActivity  
| Responsibilities  | Collaborators |
| ----------------- | ------------- |
| Allow editing or deletion of profile details | AdministratorEditActivity |
| Allow editing or deletion of event details | AdministratorController |
| Allow editing of images | Image |
| Allow deletion of images | AdministratorDB |

### AdministratorController  
| Responsibilities  | Collaborators |
| ----------------- | ------------- |
| Manage navigation and the interactions within the app | Administrator |
| Add/delete an event and updates AdministratorDB and AdministratorActivity to reflect the changes | AdministratorEditActivity |
| Add/delete a profile and updates AdministratorDB and AdministratorActivity to reflect the changes | AdministratorActivity |
| Add/delete an image and updates AdministratorDB and AdministratorActivity to reflect the changes | AdministratorDB |

### AdministratorDB
| Responsibilities  | Collaborators |
| ----------------- | ------------- |
| Adds the event to the Firebase Firestore database | AdministratorController |
| Adds the profile to the Firebase Firestore database | AdministrationDBCollector|
| Adds the image to the Firebase Firestore database | Administrator |
| Edit/Delete the event in the Firebase Firestore database | |
| Edit/Delete the profile in the Firebase Firestore database | |
| Edit/Delete the image in the Firebase Firestore database | |
| Get event data from the Firebase Firestore database | |
| Get profile data from the Firebase Firestore database | |
| Get image data from the Firebase Firestore database | |

### AdministratorDBConnector
| Responsibilities  | Collaborators |
| ----------------- | ------------- |
| Connects Firebase Firestore to the AdministratorDB | AdministratorDB|


### Administrator
| Responsibilities  | Collaborators |
| ----------------- | ------------- |
| Keeps the event data and the description | AdministratorController |
| Keeps the profile picture of the user | AdministrationDBCollector |
| Keeps the image data of the user | Administrator |

-----------------------------------------------------------------
# Image
### ImageMaker
| Responsibilities  | Collaborators |
| ----------------- | ------------- |
|Generate and modify images based on user specifications| ImageDB |
| Enable the creation of custom images tailored to user requirements| |
| Provide default image options based on input parameters| |

### ImageEditor 
| Responsibilities  | Collaborators |
| ----------------- | ------------- |
| Provides tools for image manipulation and enhancement | ImageDB |
| Supports image deletion | |

### ImageDB 
| Responsibilities  | Collaborators |
| ----------------- | ------------- |
| Remove images from the database | |
| Retrieve images from the database | |
|Stores images in database | |
| Ensure data security | |

### ImageDBConnector
| Responsibilities  | Collaborators |
| ----------------- | ------------- |
| Connects Firebase Firestore to ImageDB | ImageDB |

### Image
| Responsibilities  | Collaborators |
| ----------------- | ------------- |
| Stores information about the image |ImageMaker |
| Allows access to facilities like creation, editing, and storing |ImageEditor |
|| ImageDB |
|| ImageDBConnector|
------------------------------------------------------------------
