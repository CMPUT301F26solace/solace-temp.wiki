# User Interface Mockups & Screen Descriptions

**Project Requirement Coverage:** `US 01.01.01` through `US 03.07.01`

---

## 1. Entrant User Interface Flow

| 1. QR Code Scan | 2. Profile & Settings | 3. Campsite Details | 4. Lottery Notifications |
| :---: | :---: | :---: | :---: |
| <img width="412" alt="image" src="https://github.com/user-attachments/assets/8f6bbe72-ebfe-4973-8f82-38720bee19f5" /> | <img width="412" height="450" alt="image" src="https://github.com/user-attachments/assets/4b4e7744-67b3-4f2d-9cba-e95fa446d956" /> | <img width="412" alt="image" src="https://github.com/user-attachments/assets/6b775a24-bb72-4013-9bf9-b26d51d4480b" /> | <img width="412" height="450" alt="image" src="https://github.com/user-attachments/assets/ff747871-08d5-4be4-8b38-a295306c29e0" /> |

### Entrant Screen Descriptions

#### 1. Entrance & QR Code Scan Screen `[US 01.12.01]`
- **Purpose:** Allows prospective campsite entrants to scan promotional QR codes using their device camera or search manually.
- **Key Components:** Camera overlay box with viewfinder alignment markers, primary "Scan QR Code" button, manual input search bar, and fixed bottom navigation bar.

#### 2. Entrant Profile & Settings Screen `[US 01.02.01, US 01.02.02, US 01.03.01, US 01.03.02, US 01.03.03, US 01.04.03, US 01.07.03, US 01.08.01]`
- **Purpose:** Manages entrant profile details, preferences, and identification without requiring passwords.
- **Key Components:** Deterministic default avatar generated from initials, custom profile image upload/remove actions, form fields for Name, Email, and Phone Number, notification opt-out toggle switch, and read-only Device ID indicator tag.

#### 3. Campsite Details & Waiting List Screen `[US 01.01.01, US 01.01.02, US 01.01.05, US 01.01.06]`
- **Purpose:** Displays complete campsite information and enables joining/leaving the campsite waiting list.
- **Key Components:** High-resolution campsite poster header banner, campsite title (e.g., Banff National Park Campsite), price ($65 per night), registration period, geolocation requirement warning badge, primary "Join Waiting List" button, and "Leave Waiting List" button.

#### 4. Entrant Notifications & Lottery Status Screen `[US 01.04.01, US 01.04.02, US 01.05.01, US 01.05.02, US 01.05.03]`
- **Purpose:** Displays real-time updates and lottery draw results for joined campsites.
- **Key Components:** Selected "Won Lottery" card (e.g., Banff National Park Campsite) with prominent "Accept Invitation" (green) and "Decline Invitation" (red) action buttons, and "Not Selected - Waiting List" status cards (e.g., Jasper National Park Campsite).

---

## 2. Campsite Owner User Interface Flow

| 5. Register Campsite | 6. Campsite Profile | 7. Waiting List & Map | 8. Lottery Sampling |
| :---: | :---: | :---: | :---: |
| <img width="412" height="550" alt="image" src="https://github.com/user-attachments/assets/4d7cc976-ff96-4fd3-82ae-80b7c759e18e" /> | <<img width="412" height="550" alt="image" src="https://github.com/user-attachments/assets/470bc815-0e9e-4eda-bb7e-79ac383864a2" /> | <img width="412" height="550" alt="image" src="https://github.com/user-attachments/assets/4708e4ad-a60d-42bb-abbf-6d81368b0248" /> | <img width="412" height="550" alt="image" src="https://github.com/user-attachments/assets/bcc6e926-7da3-462f-b3f4-84188d6565ad" /> |

### Campsite Owner Screen Descriptions

#### 5. Campsite Owner Register Campsite Screen `[US 02.01.01, US 02.01.02, US 02.03.01, US 02.04.01, US 02.04.02]`
- **Purpose:** Enables campsite owners to configure new campsites, upload promotional material, and set lottery parameters.
- **Key Components:** Inputs for Title (e.g., Hinton-Grande Cache Campsite), Dates, Price ($65 per night), Registration Window, Maximum Occupancy, Description (Amenities), and Tags; toggle switch for maximum waiting list cap; toggle switch for mandatory geolocation verification; poster upload region; and "Generate QR Code & Publish" button.

#### 6. Campsite Profile Management Screen `[US 02.01.03]`
- **Purpose:** Manages campsite information and contact details.
- **Key Components:** Campsite Name (e.g., Hinton-Grande Cache area), Physical Address, Contact Phone, Contact Email, and "Save Campsite Profile" action button.

## Storyboard Sequences
### Entrant Storyboard
<img width="800" height="650" alt="image" src="https://github.com/user-attachments/assets/bd55cf08-d1e5-4278-b567-d3ee933880be" />

## Campsite Owner Storyboard
<img width="800" height="650" alt="image" src="https://github.com/user-attachments/assets/ff7d8bea-824a-49b6-b4b9-b17cfb868425" />

#### 7. Waiting List & Map Screen `[US 02.02.01]`
- **Purpose:** Allows the campsite owner to view waiting-list entrants and their map join locations.
- **Key Components:** Interactive map displaying join location pins, campsite header details, and a waitlist showing entrant names and join times.

#### 8. Lottery Sampling Screen `[US 02.05.01]`
- **Purpose:** Enables the owner to invite random entrants, cancel non-responsive applicants, and draw replacements when invitees decline.
- **Key Components:** Sample size input field, "Run Lottery Draw" button, "Draw Replacement Applicant" button, and a list of invited entrants with "Cancel Entrant" action buttons.