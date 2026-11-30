# User Interface Mockups & Screen Descriptions


## 1. Entrant User Interface Flow

| 1. QR Code Scan | 2. Profile & Settings | 3. Campsite Details | 4. Lottery Notifications |
| :---: | :---: | :---: | :---: |
| <img width="412" height="1136" alt="Screen 1 · QR code scan" src="https://github.com/user-attachments/assets/7d9bd55e-0e80-4638-b331-1e2393dc9dd4" /> | <img width="412" height="1136" alt="Screen 2 · Profile   settings" src="https://github.com/user-attachments/assets/4ed55bd6-6477-4c6b-8b86-c2614d765bc9" /> | <img width="412" height="1136" alt="Screen 3 · Campsite details   waiting list" src="https://github.com/user-attachments/assets/0bd6e8c0-480e-44fe-8061-4840c3acf554" /> | <img width="412" height="1136" alt="Screen 4 · Lottery notifications" src="https://github.com/user-attachments/assets/3a54bdbb-8564-48c4-956d-c5df261e4ec7" /> |

### Entrant Screen Descriptions

#### 1. Entrance & QR Scan Screen
- Prospective campers can scan promotional QR codes from posters using their device camera to immediately view campsite details, or navigate to the Search tab to filter and browse campsites manually.

#### 2. Entrant Profile & Settings Screen
- Campers are identified automatically by their device without using a username or password. This screen allows campers to update their personal information (such as name, email, and phone number), manage notification preferences or opt out of push alerts entirely, view their active and past reservations, review app policies and guidelines, or delete their profile from the app.

#### 3. Campsite Search, Details & Waitlist Screen
- Campers can search and filter campsites by location, date, and number of guests to display a filtered list of matching campsites. This screen displays summary information (including campsite name, location, maximum occupancy, and rating) as well as full campsite details. Campers can leave a rating for a campsite, join an active lottery waitlist directly from the details view, or leave the waitlist if they change their mind.

#### 4. Notifications, Bookings & Lottery Results Screen
- Displays notifications when a camper wins or loses a campsite lottery. Winners can view available booking dates, choose which campsite and dates to reserve in a multi-campsite lottery, confirm that they have read the campsite rules and policies, or decline the reservation. Campers can view lists of their active, past, and cancelled reservations, cancel an active reservation, and receive confirmation of reservations or cancellations via in-app notification or a downloadable CSV file.

---

## 2. Campsite Owner User Interface Flow

| 5. Register Campsite | 6. Campsite Profile | 7. Lottery Sampling |
| :---: | :---: | :---: |
| <img width="208" height="568" alt="Screenshot 2026-11-30 at 2 03 26 AM" src="https://github.com/user-attachments/assets/8272aad8-ddf3-485d-adc8-6eef7c4eb59b" /> | <img width="412" height="1136" alt="Screen 6 · Campsite profile" src="https://github.com/user-attachments/assets/2a2c9d98-ce62-45a6-b410-1e91f44819d7" /> | <img width="412" height="1136" alt="Screen 8 · Lottery control" src="https://github.com/user-attachments/assets/33323274-ed0c-42d3-86b6-76a39b6839fd" /> |

### Campsite Owner Screen Descriptions

#### 5. Register & List Campsite Screen
- Campsite owners can register a campsite with the app by providing campsite details, including name, location, description (amenities), maximum occupancy, map location, optional promotional images, and tags. Owners can create a lottery listing for a single campsite or multiple campsites over a specific registration period and booking period, set the number of lottery winners, set an optional maximum capacity for the waitlist, and automatically generate a unique promotional QR code that links directly to the listing upon publishing.

#### 6. Campsite Profile & Management Screen
- Allows campsite owners to view a list of all their registered campsites, view specific campsite details, update campsite information, modify active lottery listings, and check a calendar view of currently booked dates.

#### 7. Lottery Control & Entrant Communication Screen
- Allows owners to run automatic lottery draws after the registration period ends, draw replacement applicants, send notifications directly to entrants on the waitlist, view a log of all sent notifications, send direct messages to entrants who are reserving their campsite, and reject or cancel reservations when necessary.

---

## 3. Admin User Interface Flow

| 8. Admin: Campsite Registry | 9. Admin: User Directory | 10. Platform Notification Logs |
| :---: | :---: | :---: |
| <img width="412" height="892" alt="Admin_ Campsite Registry" src="https://github.com/user-attachments/assets/a86612dc-2aef-4d39-a585-9df8693d2ba5" /> | <img width="412" height="892" alt="Admin_ User Directory" src="https://github.com/user-attachments/assets/f90cc62c-d47a-4e92-a927-6eca179586bb" /> | <img width="412" height="892" alt="Platform Notification Logs" src="https://github.com/user-attachments/assets/8170101b-4f1e-440a-b071-2544faf5c8b3" /> |

### Admin Screen Descriptions

#### 8. Admin: Campsite Registry Screen
- Allows administrators to browse, search, and filter all registered campsites by name, location, owner ID, date, lottery status, or listing state (`ACTIVE`, `DRAFT`, `FLAGGED`). Admins can open any campsite for detailed inspection and moderation or remove policy-violating listings (with override warnings and automatic cleanup when active reservations or open lotteries exist).

#### 9. Admin: User Directory Screen
- Provides a searchable and filterable directory of all platform accounts across `ENTRANT` and `CAMPSITE_OWNER` roles, displaying account status (`ACTIVE` or `SUSPENDED`), device ID, and registration date. Administrators can inspect detailed account overviews and remove user profiles or policy-violating campsite owners with audit logging.

#### 10. Platform Notification & Audit Logs Screen
- Serves as the administrative oversight and logging hub, organizing records across **Communication Logs**, **Notification Logs**, and **Media Directory** tabs. Administrators can search and filter platform-wide lottery draw alerts and owner broadcasts by user ID, campsite ID, type, delivery status, or date range, inspect full message content and recipient breakdowns, audit owner–entrant conversation threads, and moderate uploaded promotional imagery.


## Storyboard Sequences
### Entrant Storyboard
<img width="800" height="900" alt="image" src="https://github.com/user-attachments/assets/bd55cf08-d1e5-4278-b567-d3ee933880be" />

## Campsite Owner Storyboard
<img width="800" height="650" alt="image" src="https://github.com/user-attachments/assets/ff7d8bea-824a-49b6-b4b9-b17cfb868425" />
