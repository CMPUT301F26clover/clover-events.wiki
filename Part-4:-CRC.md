# Actors

### Entrant

| Responsibilities | Collaborators |
|---|---|
| Search and filter campsites; view summaries and details | Entrant profile |
| Join and leave lottery waiting lists | Campsite |
| Receive lottery notifications | CampsiteSearch |
| View winning offers, choose a campsite and dates, reserve, or decline | Lottery |
| Receive reservation and cancellation confirmations | WaitingList |
| View and cancel reservations | LotteryResult |
| Update personal information and profile image | Reservation |
| Delete the entrant profile | Review |
| Opt out of notifications and view app policy | Message |
| Scan promotional QR codes | NotificationService |
| Rate and review campsites | DeviceId |
| Message an owner about a reservation | ImageAsset |
|  | CampsiteQrCode |
|  | ReservationCsv |

### CampsiteOwner

| Responsibilities | Collaborators |
|---|---|
| Register, update, view, and list campsites | Campsite |
| Provide campsite details, map location, image, and tags | CampsiteRepository |
| Set availability and view booked dates | AvailabilitySchedule |
| Generate a promotional QR code | CampsiteQrCode |
| Create and update lotteries for one or more campsites, including those belonging to other owners | Lottery |
| Set lottery periods, winner count, and optional waitlist capacity | WaitingList |
| Have winners drawn automatically | LotteryDrawService |
| View and reject reservations | Reservation |
| View lottery waiting lists | NotificationService |
| Notify waitlisted entrants and view sent notifications | NotificationLog |
| Require acknowledgement of campsite rules and policies | Policy |
| Message an entrant about a reservation | Message |

### Admin

| Responsibilities | Collaborators |
|---|---|
| Browse and remove campsites, profiles, and images | Campsite |
| Remove owners who violate app policy | Entrant profile |
| Review notification and owner-message logs | Owner profile |
| Remove ratings and reviews that violate app policy | ImageAsset |
| Also act as an owner and/or entrant | NotificationLog |
|  | MessageLog |
|  | Review |
|  | UserRole |
|  | OwnerRemovalService |

# Domain Model

### Entrant Profile

| Responsibilities | Collaborators |
|---|---|
| Hold ID, name, email, phone, notification preference, and profile image | Entrant |
| Support profile updates and deletion | EntrantRepository |
|  | DeviceId |
|  | ImageAsset |
|  | NotificationService |

### Owner Profile

| Responsibilities | Collaborators |
|---|---|
| Hold owner ID and contact information | CampsiteOwner |
| Support profile updates and removal | OwnerRepository |
|  | SharedProfileSaver |
|  | UserRole |

### UserRole

| Responsibilities | Collaborators |
|---|---|
| Represent entrant, owner, and admin roles | DeviceId |
| Resolve the roles available to a user | UserAccountRepository |
| Support multiple roles for one user | MainActivity |

### Campsite

| Responsibilities | Collaborators |
|---|---|
| Hold name, description, amenities, location, occupancy, price, tags, rules, cancellation policy, owner, and image | CampsiteOwner |
| Provide availability and rating information | CampsiteRepository |
| Supply summary and detail information | AvailabilitySchedule |
| Be identifiable by a promotional QR code | Policy |
|  | ImageAsset |
|  | Review |
|  | CampsiteQrCode |
|  | Lottery |

### AvailabilitySchedule

| Responsibilities | Collaborators |
|---|---|
| Hold dates made available by an owner | Campsite |
| Identify booked and open dates | Reservation |
| Support first-come, first-served booking | CampsiteOffer |
| Release dates after cancellation or rejection | CampsiteSearch |

### Policy

| Responsibilities | Collaborators |
|---|---|
| Provide app-wide policy and guidelines | Entrant |
| Hold campsite rules and cancellation policy | Campsite |
| Support acknowledgement before reservation | Reservation |

### Lottery

| Responsibilities | Collaborators |
|---|---|
| Hold one or more campsites, including campsites from multiple owners | Campsite |
| Hold registration and booking periods, winner count, and optional waitlist capacity | CampsiteOwner |
| Track state, draw number, winners, and losers | WaitingList |
| Validate configuration, updates, joins, and departures | LotteryResult |
| Support draws and redraws | LotteryRepository |
|  | LotteryDrawService |

### WaitingList

| Responsibilities | Collaborators |
|---|---|
| Hold entrants and join timestamps for a lottery | Lottery |
| Add and remove entrants and enforce capacity | Entrant |
| Provide the list to relevant owners | CampsiteOwner |
|  | LotteryRepository |

### LotteryResult

| Responsibilities | Collaborators |
|---|---|
| Record winners and losers for a draw | Lottery |
| Support a winner’s opportunity and response | Entrant |
| Preserve draw history | CampsiteOffer |
|  | LotteryRepository |
|  | NotificationService |

### CampsiteOffer

| Responsibilities | Collaborators |
|---|---|
| Present eligible campsites, available dates, and rules to a winner | LotteryResult |
| Support reservation or decline | Campsite |
|  | AvailabilitySchedule |
|  | WinsRepository |
|  | Reservation |

### Reservation

| Responsibilities | Collaborators |
|---|---|
| Hold entrant, campsite, dates, status, and rules acknowledgement | Entrant |
| Represent active, past, cancelled, or rejected reservations | Campsite |
| Support creation after rules acknowledgement | CampsiteOwner |
| Support cancellation and rejection | Policy |
| Supply data for confirmations, CSV, messaging, and reviews | AvailabilitySchedule |
|  | ReservationRecordRepository |
|  | ReservationCsv |
|  | NotificationService |
|  | Message |
|  | Review |

### Review

| Responsibilities | Collaborators |
|---|---|
| Hold a rating and optional written review | Entrant |
| Associate the review with an entrant, campsite, and reservation | Campsite |
| Support display and average-rating calculation | Reservation |
| Support admin removal | ReviewRepository |
|  | Admin |

### Message

| Responsibilities | Collaborators |
|---|---|
| Hold reservation, participants, sender role, text, and timestamp | Entrant |
| Support communication between entrant and owner | CampsiteOwner |
| Support admin review | Reservation |
|  | MessageRepository |
|  | MessageLog |

### Notification

| Responsibilities | Collaborators |
|---|---|
| Hold recipient, sender, type, message, timestamp, and status | Entrant |
| Represent lottery, waitlist, reservation, and cancellation notifications | Lottery |
|  | Reservation |
|  | NotificationService |
|  | NotificationLog |

### ImageAsset

| Responsibilities | Collaborators |
|---|---|
| Represent a campsite promotional image or entrant profile image | Campsite |
| Support upload, replacement, display, and removal | Entrant profile |
| Support admin browsing and removal | ImageRepository |
|  | Admin |

### NotificationLog

| Responsibilities | Collaborators |
|---|---|
| Store notification records for owner and admin review | Notification |
|  | NotificationLogRepository |
|  | CampsiteOwner |
|  | Admin |

### MessageLog

| Responsibilities | Collaborators |
|---|---|
| Store message records for admin review | Message |
|  | MessageLogRepository |
|  | Admin |

# Services and Helpers

### LotteryDrawService

| Responsibilities | Collaborators |
|---|---|
| Automatically draw winners after registration ends | Lottery |
| Save results and support redraws | WaitingList |
| Trigger win and loss notifications | LotteryResult |
|  | LotteryRepository |
|  | NotificationService |
|  | LotteryMonitor |

### LotteryMonitor

| Responsibilities | Collaborators |
|---|---|
| Manage lottery monitors | Lottery |
| Stop monitors that are no longer needed | LotteryDrawService |
|  | OwnerApp |

### NotificationService

| Responsibilities | Collaborators |
|---|---|
| Send lottery and owner waitlist notifications | Notification |
| Support reservation and cancellation confirmations | Entrant |
| Respect notification preferences | Lottery |
| Record notifications for review | Reservation |
|  | NotificationLog |
|  | NotificationRepository |
|  | NotificationLogRepository |

### CampsiteSearch

| Responsibilities | Collaborators |
|---|---|
| Search campsite listings by text | Campsite |
| Filter by location, date, and guest count | CampsiteRepository |
| Return matching summaries | AvailabilitySchedule |
|  | Entrant |

### CampsiteQrCode

| Responsibilities | Collaborators |
|---|---|
| Generate a unique QR code linked to a campsite | Campsite |
| Decode a scanned campsite link | CampsiteRepository |
| Open campsite details | CampsiteDetailScreen |
|  | Entrant |

### DeviceId

| Responsibilities | Collaborators |
|---|---|
| Generate and retain an installation-specific identifier | Entrant profile |
| Identify the entrant without a username and password | UserRole |
|  | MainActivity |

### ReservationCsv

| Responsibilities | Collaborators |
|---|---|
| Produce downloadable reservation and cancellation confirmations | Reservation |
|  | ReservationConfirmationScreen |

### OwnerRemovalService

| Responsibilities | Collaborators |
|---|---|
| Remove an owner who violates app policy | UserAccountRepository |
| Handle associated roles, lotteries, reservations, campsites, and images | OwnerRepository |
|  | CampsiteRepository |
|  | ReservationRecordRepository |
|  | LotteryCancellation |
|  | ImageRepository |

### SharedProfileSaver

| Responsibilities | Collaborators |
|---|---|
| Save shared contact details to entrant and owner profiles | EntrantRepository |
|  | OwnerRepository |
|  | Entrant profile |
|  | Owner profile |

### MessageRules

| Responsibilities | Collaborators |
|---|---|
| Validate message text | Message |
| Check reservation conversation participants | Reservation |
| Select and label messages for display | ChatScreen |

### ReviewRules

| Responsibilities | Collaborators |
|---|---|
| Check review conditions | Review |
| Calculate average ratings | Reservation |
|  | ReviewScreen |

### ReservationFilters

| Responsibilities | Collaborators |
|---|---|
| Classify and filter reservations for display | Reservation |
|  | Reservation screens |

# Controllers

### CampsiteDetailsController

| Responsibilities | Collaborators |
|---|---|
| Display campsite details, map location, reviews, availability, and lottery information | Campsite |
| Handle joining and leaving a waiting list | CampsiteRepository |
| Open campsite details from a scanned QR code | Lottery |
|  | WaitingList |
|  | ReviewRepository |
|  | CampsiteQrCode |

### CampsiteSearchController

| Responsibilities | Collaborators |
|---|---|
| Collect search text and filters | CampsiteSearch |
| Display matching campsite summaries | Campsite |
|  | CampsiteRepository |

### OwnerCampsiteController

| Responsibilities | Collaborators |
|---|---|
| Collect and validate campsite details and availability | Campsite |
| Register, update, view, and list owned campsites | CampsiteRepository |
| Display or download a campsite QR code | AvailabilitySchedule |
| Display booked dates | ImageRepository |
|  | CampsiteQrCode |
|  | ReservationRecordRepository |

### LotteryController

| Responsibilities | Collaborators |
|---|---|
| Collect and validate lottery configuration | Lottery |
| Create and update lotteries | LotteryRepository |
| Display lottery status and waiting lists | WaitingList |
| Initiate draws, redraws, and waitlist notifications | LotteryDrawService |
|  | NotificationService |

### WinsController

| Responsibilities | Collaborators |
|---|---|
| Display winning offers and available campsite dates | CampsiteOffer |
| Handle a winner’s choice to reserve or decline | WinsRepository |
| Require acknowledgement of campsite rules before reservation | AvailabilitySchedule |
|  | Policy |
|  | ReservationRepository |

### ReservationController

| Responsibilities | Collaborators |
|---|---|
| Display entrant and owner reservations | Reservation |
| Handle cancellation and rejection | ReservationRecordRepository |
| Show confirmations and provide downloadable CSV | ReservationFilters |
|  | ReservationCsv |
|  | NotificationService |

### ProfileController

| Responsibilities | Collaborators |
|---|---|
| Display and update personal information and notification preferences | EntrantRepository |
| Add, update, or remove a profile image | OwnerRepository |
| Delete the entrant profile | ImageRepository |
| Display app policy and guidelines | SharedProfileSaver |
|  | Policy |

### ReviewController

| Responsibilities | Collaborators |
|---|---|
| Accept and display campsite ratings and reviews | Review |
| Validate review input | ReviewRepository |
| Display average ratings | ReviewRules |
|  | Reservation |

### MessageController

| Responsibilities | Collaborators |
|---|---|
| Display reservation conversations | Message |
| Validate and send messages between entrants and owners | MessageRepository |
| Record messages for admin review | MessageLogRepository |
|  | MessageRules |
|  | Reservation |

### AdminController

| Responsibilities | Collaborators |
|---|---|
| Browse and remove campsites, profiles, and images | CampsiteRepository |
| Initiate owner removal | EntrantRepository |
| Display notification and message logs | ImageRepository |
| Remove ratings and reviews | OwnerRemovalService |
|  | NotificationLogRepository |
|  | MessageLogRepository |
|  | ReviewRepository |

# Persistence

### EntrantRepository, OwnerRepository, and UserAccountRepository

| Responsibilities | Collaborators |
|---|---|
| Persist and retrieve profiles | Entrant profile |
| Read and update role data | Owner profile |
|  | UserRole |
|  | Firebase Firestore |

### CampsiteRepository

| Responsibilities | Collaborators |
|---|---|
| Create, retrieve, update, and delete campsites | Campsite |
| Retrieve an owner’s campsites | CampsiteOwner |
|  | Firebase Firestore |

### LotteryRepository

| Responsibilities | Collaborators |
|---|---|
| Persist lotteries and configuration updates | Lottery |
| Persist waiting-list changes | WaitingList |
| Persist and retrieve draws and results | LotteryResult |
| Provide lottery updates | LotteryDrawService |
|  | Firebase Firestore |

### WinsRepository and ReservationRepository

| Responsibilities | Collaborators |
|---|---|
| Retrieve winning offers and record responses | LotteryResult |
| Support reservation of an eligible offer | CampsiteOffer |
|  | AvailabilitySchedule |
|  | Reservation |
|  | Firebase Firestore |

### ReservationRecordRepository

| Responsibilities | Collaborators |
|---|---|
| Save and retrieve reservations | Reservation |
| Retrieve reservations for an entrant, owner, or campsite | Entrant |
| Update reservation status | CampsiteOwner |
|  | Firebase Firestore |

### ReviewRepository

| Responsibilities | Collaborators |
|---|---|
| Save, retrieve, and remove ratings and reviews | Review |
|  | Campsite |
|  | Reservation |
|  | Admin |
|  | Firebase Firestore |

### ImageRepository

| Responsibilities | Collaborators |
|---|---|
| Store, retrieve, replace, and remove images | ImageAsset |
| Support admin browsing and removal | Campsite |
|  | Entrant profile |
|  | Firebase Storage |

### MessageRepository and MessageLogRepository

| Responsibilities | Collaborators |
|---|---|
| Persist and retrieve reservation messages | Message |
| Persist and retrieve message logs | MessageLog |
|  | Reservation |
|  | Firebase Firestore |

### NotificationRepository, NotificationLogRepository, and AlertRepository

| Responsibilities | Collaborators |
|---|---|
| Persist and retrieve notifications and logs | Notification |
| Supply alerts to the entrant UI | NotificationLog |
|  | NotificationService |
|  | Firebase Firestore |