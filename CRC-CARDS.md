# Profile


| Responsibilities | Collaborators |
| :--- | :--- |
| Stores information about a user | Entrant |
| Hold personal updates such as name, email, and phone number | CampsiteOwner |
| Identify the user via their device to bypass username and password requirements | Administrator |

# Entrant

| Responsibilities | Collaborators |
| :--- | :--- |
| Declare interest in reserving a campsite on behalf of a group | Profile  |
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
|| Campsite |
|| Schedule |

# Administrator


| Responsibilities | Collaborators |
| :--- | :--- |
| Administer and moderate the application infrastructure | Profile |
| Browse and remove registered campsites, profiles, and uploaded images | Campsite |
| Remove campsite owners who violate the application policy | Notification |
| Review logs for all notifications and messages exchanged between owners and entrants | Schedule |


# Campsite


| Responsibilities | Collaborators |
| :--- | :--- |
| Store details including name, map geolocation, maximum occupancy, description, price, and rating | CampsiteOwner |
| Hold an optional promotional image, rules, and cancellation policies | Image |
| Generate and link to a scannable promotional QR code | QRCode |
| Maintain the availability schedule set by the owner | Reservation |
|| Lottery |
|| Schedule |

# Schedule


| Responsibilities | Collaborators |
| :--- | :--- |
| Connects the camp owner to Entrant to allow for shared information| CampsiteOwner |
| Connects the user to the campsite | Entrant |
| To show and share extra optional information to the entrant | Reservation |
| Maintain the information about the schedule between the owner and entrant |Notification  |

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
|| Campsite |
|| Schedule |

# Notification


| Responsibilities | Collaborators |
| :--- | :--- |
| Alert entrants when they win or lose a campsite lottery | Entrant |
| Deliver confirmations for successful campsite reservations or cancellations | Reservation |
| Store communication logs for administrative review | Administrator |
|Notifications based oh schedule| Lottery |
|| CampsiteOwner |
|| Schedule |

# Image


| Responsibilities | Collaborators |
| :--- | :--- |
| Store image data for campsite promotional pictures and entrant profile pictures | Campsite |
| Allow administrators to browse and remove uploaded images | Administrator |
|| Profile |

# QRCode


| Responsibilities | Collaborators |
| :--- | :--- |
| Generate a unique, scannable code that links directly to a specific campsite's details | Campsite |
| Process scans to allow entrants to view campsite information and join active lotteries | Entrant |
|| Lottery |

# Geolocation


| Responsibilities | Collaborators |
| :--- | :--- |
| Store latitude and longitude coordinates provided by the campsite owner | Campsite |
| Provide the entrant's current device location to view nearby campsites on a map | Entrant |
| Calculate distance between locations to allow entrants to filter campsites within a selected radius | |