# CRC Cards

## Domain Models

### Profile (with UserRole)
| Responsibilities | Collaborators |
| :--- | :--- |
| Store user identity (`deviceId`), personal details (`name`, `email`, `phone`), notification preference (`receiveNotifications`), and optional `profileImageUrl` | `UserRole` |
| Identify users automatically via device ID without requiring username/password login | `DeviceIdentityManager` |
| Track active view role (`ENTRANT`, `CAMPSITE_OWNER`, `ADMIN`) and `isAdmin` privileges | `AppRepository` |
| Support permanent profile deletion and local session reset | `ProfileAndRoleScreen` |
|  | `AdminLogsTabScreen` |

### Campsite
| Responsibilities | Collaborators |
| :--- | :--- |
| Store campsite listing details (`name`, `description`, `maxOccupancy`, `pricePerNight`, `rating`, `ratingCount`, rules, and optional `imageUrl`) | `Geolocation` |
| Associate the listing with its owning user (`ownerId`) | `Profile` |
| Store a unique promotional QR code payload (`solace://campsite/{id}`) linking directly to the campsite | `Lottery` |
| Track campsite creation metadata and active availability via reservations | `Reservation` |
| Track status (ACTIVE, DRAFT, FLAGGED) and active availability.| `CampsiteReview` |
| | `CampsiteDetailsScreen` |

### Geolocation
| Responsibilities | Collaborators |
| :--- | :--- |
| Store latitude, longitude, and human-readable location label for a campsite | `Campsite` |
| Support location-based discovery, map display, and distance filtering for entrants | `CampsiteListScreen` |

### Lottery
| Responsibilities | Collaborators |
| :--- | :--- |
| Group one or more campsites into a timed lottery with registration windows, `maxWinners`, and optional `waitlistCapacity` | `Campsite` |
| Track waitlisted entrants (`waitingListEntrantIds`), join timestamps (`waitlistJoinedAtMillis`), and selected winners (`invitedWinnerIds`) | `Profile` |
| Track draw completion (`isDrawn`) and trigger automatic or manual winner draws and redraws | `WaitingListRules` |
| | `AppNotification` |

### Reservation (with ReservationStatus & CancellationOutcome)
| Responsibilities | Collaborators |
| :--- | :--- |
| Record confirmed bookings (`campsiteId`, `entrantId`, `ownerId`, `bookedDates`, `agreedToRules`) and prevent double-booked nights via reservation slots | `Campsite` |
| Track booking lifecycle via `ReservationStatus` (`ACTIVE`, `INVITED`, `CANCELLED`, `PAST`, `REJECTED`) and `cancelledAtMillis` | `Profile` |
| Determine whether an upcoming active reservation is eligible for cancellation (`isUpcomingAndCancellable`) | `CancellationCsvExporter` |
| | `AppNotification` |

### AppNotification, BroadcastNotification & SystemNotificationLog
| Responsibilities | Collaborators |
| :--- | :--- |
| Deliver in-app alerts for lottery wins/losses, booking/cancellation confirmations, and owner waitlist broadcasts (`AppNotification`) | `Profile` |
| Track read state (`isSeen`) and clear consumed/viewed alerts | `Lottery` |
| Record owner-sent waitlist broadcast history and recipient counts (`BroadcastNotification`) | `Reservation` |
| Provide system-wide notification delivery logs for administrative review (`SystemNotificationLog`) | `WaitlistNotificationRules` |
| | `AdminNotificationsLogsScreen` |

### OwnerEntrantMessage
| Responsibilities | Collaborators |
| :--- | :--- |
| Represent direct messages exchanged between campsite owners and entrants | `Profile` |
| Maintain message history for owner-entrant communication and administrative audit review | `Reservation` |
| | `AdminMessageLogsScreen` |

### UploadedMediaAsset & CampsiteReview
| Responsibilities | Collaborators |
| :--- | :--- |
| Aggregate uploaded campsite images and profile avatars (`UploadedMediaAsset`) for admin moderation | `Campsite` |
| Store entrant ratings and reviews (`CampsiteReview`) and support soft-deletion with average rating recalculation | `Profile` |
| Record administrative moderation actions (`AdminImageRemovalLog`, `AdminRatingRemovalLog`, `AdminAuditAccessLog`) | `AdminMediaScreen`, `AdminOwnerRemovalLog`|
| | `AdminReviewsScreen` |
| | `AdminProfilesScreen` |

---

## Data, Validation & Utility Layer

### AppRepository
| Responsibilities | Collaborators |
| :--- | :--- |
| Define the reactive `StateFlow` contract for profiles, campsites, lotteries, reservations, notifications, messages, broadcasts, reviews, and media assets | `Profile` |
| Define operations for waitlist management, lottery draws/redraws, booking confirmation, cancellations, profile deletion, and admin moderation | `Campsite` |
| Decouple Compose screens from backend persistence so `FirestoreAppRepository` and `MockAppRepository` are interchangeable for production and unit testing | `Lottery` |
| | `Reservation` |
| | `CampsiteReview` |
| | `UploadedMediaAsset` |

### FirestoreAppRepository
| Responsibilities | Collaborators |
| :--- | :--- |
| Implement `AppRepository` using Firebase Firestore real-time `SnapshotListener`s and atomic transactions/batches | `AppRepository` |
| Manage media uploads and deletions in Firebase Storage (`uploadCampsiteImage`, profile avatar cleanup on deletion) | `DeviceIdentityManager` |
| Enforce waitlist rules, slot-level double-booking prevention, automatic expired lottery draws, and guarded profile deletion (`isProfileDeleted`) | `WaitingListRules` |
| | `WaitlistNotificationRules` |
| | `FirebaseFirestore` |
| | `FirebaseStorage` |

### DeviceIdentityManager
| Responsibilities | Collaborators |
| :--- | :--- |
| Generate and persist a stable hardware/device identifier for passwordless user identification on launch | `FirestoreAppRepository` |
| | `Profile` |

### CancellationCsvExporter
| Responsibilities | Collaborators |
| :--- | :--- |
| Format cancelled `Reservation` records into RFC-4180 compliant CSV content (`buildCsvContent`) | `Reservation` |
| Generate sanitized filenames (`suggestedFileName`) and write CSV files to local storage via Android `ContentResolver` (`writeToUri`) | `EntrantReservationsScreen` |

### Validation & Rules (`ProfileValidator`, `WaitingListRules`, `WaitlistNotificationRules`)
| Responsibilities | Collaborators |
| :--- | :--- |
| Validate profile form inputs (`name`, `email`, `phone`) before saving (`ProfileValidator`) | `ProfileAndRoleScreen` |
| Enforce lottery registration windows, duplicate entry checks, and waitlist capacity limits (`WaitingListRules`) | `FirestoreAppRepository` |
| Filter opt-out entrants and validate owner waitlist broadcast payloads (`WaitlistNotificationRules`) | `Lottery` |

---

## UI Layer (Single Activity + Jetpack Compose Screens)

### MainActivity
| Responsibilities | Collaborators |
| :--- | :--- |
| Serve as the single-activity entry point for the application | `AppRepository` |
| Initialize `FirestoreAppRepository` and host the Jetpack Compose `NavHost` and role-based bottom navigation | `AppScreens` |
| Enforce admin-only route protection and handle post-deletion session reset navigation | `ProfileAndRoleScreen` |
| | `CampsiteListScreen` |
| | `OwnerCampsitesScreen` |
| | `AdminCampsitesScreen` |
| | `Navhost` |
| | `BottomNavItam` |
| | `AdminReviewScreen` |

### ProfileAndRoleScreen (with PolicyAndGuidelinesScreen)
| Responsibilities | Collaborators |
| :--- | :--- |
| Display and edit the current user's name, email, phone, and notification opt-in toggle | `AppRepository` |
| Display Admin View Navigation role switching (`ENTRANT`, `CAMPSITE_OWNER`, `ADMIN`) when `profile.isAdmin` is true | `Profile` |
| Present the permanent deletion warning dialog and invoke `deleteEntrantProfile` | `ProfileValidator` |
| Provide navigation to `EntrantReservationsScreen` and `PolicyAndGuidelinesScreen` | `MainActivity` |
| | `AdminProfileRemovalLog` |
| | `AdminOwnerRemovalLog` |

### CampsiteListScreen & CampsiteDetailsScreen (with CampsiteDialogs & QrScanScreen)
| Responsibilities | Collaborators |
| :--- | :--- |
| Display searchable and filterable campsite listings for entrants (`CampsiteListScreen`) | `AppRepository` |
| Display detailed campsite information, amenities, rules, promotional images, and active lotteries (`CampsiteDetailsScreen`) | `Campsite` |
| Scan promotional campsite QR codes to open campsite details directly (`QrScanScreen`) | `Geolocation` |
| Allow entrants to join or leave active lottery waiting lists via `LotteryWaitingListSection` and dialogs (`CampsiteDialogs`) | `Lottery` |
| | `Profile` |
| | `AdminNotificationsLogScreen` |
| | `AdminRatingRemovalLog` |
| | `AdminMediaScreen` |
| | `AdminReviewsScreen` |

### CampsiteReservationScreen, EntrantReservationsScreen & EntrantNotificationsScreen
| Responsibilities | Collaborators |
| :--- | :--- |
| Allow winning entrants to select check-in/check-out dates, agree to campsite rules, and confirm bookings (`CampsiteReservationScreen`) | `AppRepository` |
| Display active, past, and cancelled reservations, handle entrant cancellation prompts, and trigger CSV export (`EntrantReservationsScreen`) | `Reservation` |
| Display lottery win/loss alerts, owner broadcasts, and cancellation confirmations, and allow accepting/declining invitations (`EntrantNotificationsScreen`) | `AppNotification` |
| | `CancellationCsvExporter` |
| | `Lottery` |
| | `BroadcastNotification` |

### OwnerCampsitesScreen, CreateCampsiteScreen, OwnerReservationsScreen & OwnerCalendarScreen
| Responsibilities | Collaborators |
| :--- | :--- |
| Allow campsite owners to browse, create, and edit campsite listings and upload campsite images (`OwnerCampsitesScreen`, `CreateCampsiteScreen`) | `AppRepository` |
| View incoming and confirmed campsite reservations and cancel upcoming reservations with a reason (`OwnerReservationsScreen`, `OwnerBookingUtils`) | `Campsite` |
| Display booked and available dates across an owner's campsites (`OwnerCalendarScreen`) | `Reservation` |

### OwnerLotteriesScreen, LotteryDetailsScreen, OwnerWaitlistScreen & OwnerSentNotificationsScreen
| Responsibilities | Collaborators |
| :--- | :--- |
| Allow campsite owners to create and configure lotteries, registration windows, waitlist capacities, and winner counts (`OwnerLotteriesScreen`, `LotteryDialogs`) | `AppRepository` |
| Display lottery status, trigger manual winner draws/redraws, and inspect waiting list entrants (`LotteryDetailsScreen`, `OwnerWaitlistScreen`, `LotteryWaitingListSection`) | `Lottery` |
| Compose and send waitlist broadcast notifications (`WaitlistNotificationDialog`) and view sent broadcast history (`OwnerSentNotificationsScreen`) | `BroadcastNotification` |

### Admin Moderation & Audit Screens (`AdminCampsitesScreen`, `AdminProfilesScreen`, `AdminProfileDetailsScreen`, `AdminMediaScreen`, `AdminReviewsScreen`, `AdminLogsTabScreen`)
| Responsibilities | Collaborators |
| :--- | :--- |
| Browse and remove policy-violating campsites (`AdminCampsitesScreen`) and inspect/manage user profiles (`AdminProfilesScreen`, `AdminProfileDetailsScreen`) | `AppRepository` |
| Browse and moderate uploaded campsite images and profile avatars (`AdminMediaScreen`) and remove policy-violating reviews (`AdminReviewsScreen`) | `UploadedMediaAsset` |
| Review system notification logs (`AdminNotificationLogsScreen`) and owner-entrant message logs (`AdminMessageLogsScreen`) via `AdminLogsTabScreen` | `CampsiteReview` |
| | `SystemNotificationLog` |
| | `OwnerEntrantMessage` |