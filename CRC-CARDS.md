# Profile

| Responsibilities | Collaborators |
| :--- | :--- |
| Stores information about a user | Entrant |
| Hold personal updates such as name, email, and phone number | CampsiteOwner |
| Identify the user via their device to bypass username and password requirements | Administrator |

# Entrant

| Responsibilities | Collaborators |
| :--- | :--- |
| Declare interest in reserving a campsite on behalf of a group | Profile |
| Search and filter campsites by location, date, and number of guests | Campsite |
| Join or leave the waiting list for an active campsite lottery | Lottery |
| Choose a campsite, accept available dates, or decline the reservation if selected as a lottery winner | Reservation |
| Cancel reservations and opt out of receiving notifications | Notification |

# CampsiteOwner

| Responsibilities | Collaborators |
| :--- | :--- |
| Create, register, and manage campsite listings | Profile |
| List campsites in a lottery, setting the registration period, booking period, and number of winners | Lottery |
| Reject reservations and view currently booked dates | Reservation |
| Send messages and notifications to entrants on the lottery waitlist | Notification |
| | Campsite |

# Administrator

| Responsibilities | Collaborators |
| :--- | :--- |
| Administer and moderate the application infrastructure | Profile |
| Browse and remove registered campsites, profiles, and uploaded images | Campsite |
| Remove campsite owners who violate the application policy | CampsiteOwner |
| Review logs for all notifications and messages exchanged between owners and entrants | Notification |
| | Image |

# Campsite

| Responsibilities | Collaborators |
| :--- | :--- |
| Store details including name, map geolocation, maximum occupancy, description, price, and rating | CampsiteOwner |
| Hold an optional promotional image, rules, and cancellation policies | Image |
| Generate and link to a scannable promotional QR code | QRCode |
| Maintain the availability schedule set by the owner | Reservation |
| | Lottery |

# Lottery

| Responsibilities | Collaborators |
| :--- | :--- |
| Pool interested entrants into a waiting list for a specific block of time | Campsite |
| Enforce an optional capacity limit for the waitlist | Entrant |
| Automatically draw the specified number of winning entrants once the registration period ends | Notification |

# Reservation

| Responsibilities | Collaborators |
| :--- | :--- |
| Confirm a campsite booking opportunity on a first-come, first-served basis for selected lottery winners | Entrant |
| Maintain records of active, past, and cancelled reservations | CampsiteOwner |
| Generate downloadable CSV confirmations for reservations and cancellations | Notification |
| | Campsite |

# Notification

| Responsibilities | Collaborators |
| :--- | :--- |
| Alert entrants when they win or lose a campsite lottery | Entrant |
| Deliver confirmations for successful campsite reservations or cancellations | Reservation |
| Store communication logs for administrative review | Administrator |
| | Lottery |
| | CampsiteOwner |

# Image

| Responsibilities | Collaborators |
| :--- | :--- |
| Store image data for campsite promotional pictures and entrant profile pictures | Campsite |
| Allow administrators to browse and remove uploaded images | Administrator |
| | Profile |

# QRCode

| Responsibilities | Collaborators |
| :--- | :--- |
| Generate a unique, scannable code that links directly to a specific campsite's details | Campsite |
| Process scans to allow entrants to view campsite information and join active lotteries | Entrant |
| | Lottery |

# Geolocation

| Responsibilities | Collaborators |
| :--- | :--- |
| Store latitude and longitude coordinates provided by the campsite owner | Campsite |
| Provide the entrant's current device location to view nearby campsites on a map | Entrant |
| Calculate distance between locations to allow entrants to filter campsites within a selected radius | |

# Message

| Responsibilities | Collaborators |
| :--- | :--- |
| Facilitate direct communication between campsite owners and entrants who have reserved a campsite | CampsiteOwner |
| Maintain message logs for administrative review | Entrant |
| | Administrator |

# FirebaseController

| Responsibilities | Collaborators |
| :--- | :--- |
| Handle CRUD operations for campsites, profiles, and reservations in the database | Campsite |
| Manage image uploads and retrievals from cloud storage | Profile |
| Fetch real-time status updates for lotteries and waitlists | Reservation |
| | Image |
| | Lottery |

# MainActivity

| Responsibilities | Collaborators |
| :--- | :--- |
| Serve as the primary entry point and host navigation fragments for the application | Entrant |
| Display a filtered list or map of available campsites to entrants | CampsiteOwner |
| | Administrator |
| | Campsite |
| | Geolocation |
| | FirebaseController |

# CampsiteDetailsFragment

| Responsibilities | Collaborators |
| :--- | :--- |
| Display comprehensive campsite information, availability schedules, and promotional images | Campsite |
| Provide the user interface for entrants to join the lottery waiting list | Image |
| | Lottery |
| | Entrant |
| | FirebaseController |

# ProfileActivity

| Responsibilities | Collaborators |
| :--- | :--- |
| Display current user information and allow updates to personal details | Profile |
| Provide the user interface to upload or delete a profile picture | Image |
| | FirebaseController |

# LotteryManagementActivity

| Responsibilities | Collaborators |
| :--- | :--- |
| Allow campsite owners to configure lottery periods, waitlist capacity, and winner counts | Lottery |
| Provide the interface to trigger the winner draw and view selected entrants | CampsiteOwner |
| | Entrant |
| | FirebaseController |