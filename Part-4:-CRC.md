# Actors

### Entrant

| Responsibilities | Collaborators |
|---|---|
| Search and filter campsites by text, location, dates and guest count; view summaries and details | Entrant profile |
| Join and leave lottery waiting lists | Campsite |
| Receive lottery, waitlist, reservation and cancellation notifications | CampsitesScreen |
| Opt out of notifications | Lottery |
| View wins, choose a campsite and nights, reserve, or decline | WaitingList |
| View reservation and cancellation confirmations and download them as CSV | CampsiteOffer |
| View active, past and cancelled reservations, and cancel a reservation | WinsRepository |
| Update personal information and profile image | Reservation |
| Delete the entrant profile | Review |
| View the app policy and guidelines | Message |
| Scan promotional QR codes | NotificationService |
| Rate and review campsites after a stay | DeviceId |
| Message an owner about a reservation | ProfileImageUpload |
|  | EntrantRemovalService |
|  | CampsiteQrCode |
|  | ReservationCsv |
|  | PolicySection |

### CampsiteOwner

| Responsibilities | Collaborators |
|---|---|
| Register, update, view and list campsites | Campsite |
| Provide campsite details, map location, image, tags and rules | CampsiteRepository |
| Set available dates and view booked dates | CampsiteImageUpload |
| Generate and download a promotional QR code | CampsiteQrCode |
| Create and update lotteries for one or more of their campsites | Lottery |
| Invite other owners to a lottery, or accept or decline an invitation and list their own campsites in a shared lottery | WaitingList |
| Set lottery periods, winner count and optional waitlist capacity | LotteryDrawService |
| Have winners drawn automatically when registration ends, or draw early | Reservation |
| View lottery waiting lists | NotificationService |
| Notify waitlisted entrants and view sent notifications | NotificationRepository |
| View reservations for their own campsites and reject them | Message |
| Message an entrant about a reservation | ReservationNotices |

### Admin

| Responsibilities | Collaborators |
|---|---|
| Browse and remove campsites, entrant and owner profiles, and campsite images | Campsite |
| Remove owners who violate app policy | Entrant profile |
| Review the notification log and the owner–entrant message log | Owner profile |
| Remove ratings and reviews that violate app policy | CampsiteImageStorage |
| Also act as an owner and/or entrant | NotificationLog |
|  | MessageLog |
|  | Review |
|  | UserRole |
|  | OwnerRemovalService |

# Domain Model

### Entrant profile (Entrant)

| Responsibilities | Collaborators |
|---|---|
| Hold ID, name, email, phone, notification preference and profile image URL | Entrant |
| Support profile updates and deletion | EntrantRepository |
|  | DeviceId |
|  | ProfileImageUpload |
|  | NotificationService |
|  | EntrantRemovalService |

### Owner profile (Owner)

| Responsibilities | Collaborators |
|---|---|
| Hold owner ID, name, email and phone | CampsiteOwner |
| Support profile updates and removal | OwnerRepository |
| Supply the owner's name to entrants and to shared-lottery invitations | SharedProfileSaver |
|  | UserRole |

### UserRole

| Responsibilities | Collaborators |
|---|---|
| Represent entrant, owner and admin roles | DeviceId |
| Resolve the roles available to a device | UserAccountRepository |
| Support multiple roles for one user, chosen on the prompt screen | MainActivity |
|  | PromptScreen |

### Campsite

| Responsibilities | Collaborators |
|---|---|
| Hold name, description, location, latitude and longitude, maximum occupancy, price, rating, tags, rules, owner, image URL and available dates | CampsiteOwner |
| Supply summary and detail information | CampsiteRepository |
| Be identifiable by a promotional QR code | StayNights |
|  | Review |
|  | CampsiteQrCode |
|  | Lottery |

### StayNights (availability)

| Responsibilities | Collaborators |
|---|---|
| Work out the nights a winner can reserve: the campsite's available dates that are not past and not booked | Campsite |
| Check that every night of a chosen stay is free | CampsiteOffer |
| Count and list the nights of a stay | Reservation |
| Booked nights are kept per campsite and night so each night is booked once, first come first served | FirestoreWinsRepo |
| Booked nights are released when a reservation is cancelled or rejected | FirestoreReservationRecordRepo |
|  | ReserveRules |

### PolicySection (app policy)

| Responsibilities | Collaborators |
|---|---|
| Hold the app-wide policy and guidelines shown to entrants | Entrant |
| Campsite-specific rules are held by Campsite.rules and must be accepted before reserving | AppPolicyScreen |
|  | Campsite |

### Lottery

| Responsibilities | Collaborators |
|---|---|
| Hold one or more campsites, including campsites listed by partner owners in a shared lottery | Campsite |
| Hold invited owners and partner owners | CampsiteOwner |
| Hold registration and booking periods, winner count and optional waitlist capacity | WaitingList |
| Track state, draw number, winners and losers | LotteryResult |
| Validate configuration, updates, joins, departures, invitations and partner campsite changes | LotteryRepository |
| Support draws and redraws | LotteryDrawService |
|  | LotteryDocuments |

### WaitingList

| Responsibilities | Collaborators |
|---|---|
| Hold entrants and join timestamps for a lottery | Lottery |
| Add and remove entrants and enforce capacity | Entrant |
| Provide the list to the lottery's owner and partner owners only | CampsiteOwner |
|  | LotteryRepository |

### LotteryResult

| Responsibilities | Collaborators |
|---|---|
| Record winners and losers for each draw | Lottery |
| Preserve draw history | LotteryRepository |
|  | NotificationService |

### CampsiteOffer

| Responsibilities | Collaborators |
|---|---|
| Present one campsite from a win, its free nights, price and rules | Lottery |
| Hold the lottery, draw number and booking period of the win | Campsite |
| Support reservation or decline | StayNights |
|  | WinsRepository |
|  | Reservation |

### Reservation

| Responsibilities | Collaborators |
|---|---|
| Hold entrant, campsite, owner, dates, status, rules acceptance and the lottery win it came from | Entrant |
| Represent active, past, cancelled or rejected reservations | Campsite |
| Be created from a win after the rules are accepted | CampsiteOwner |
| Support cancellation by the entrant and rejection by the owner | StayNights |
| Supply data for confirmations, CSV, messaging and reviews | ReservationRecordRepository |
|  | WinsRepository |
|  | ReservationCsv |
|  | ReservationNotices |
|  | Message |
|  | Review |

### Review

| Responsibilities | Collaborators |
|---|---|
| Hold a rating and optional written review | Entrant |
| Associate the review with an entrant and campsite | Campsite |
| Support display and average-rating calculation | Reservation |
| Support admin removal | ReviewRepository |
|  | ReviewRules |
|  | Admin |

### Message

| Responsibilities | Collaborators |
|---|---|
| Hold reservation, campsite, entrant, owner, sender role, text and timestamp | Entrant |
| Support communication between entrant and owner | CampsiteOwner |
|  | Reservation |
|  | MessageRepository |
|  | MessageLog |

### Notification

| Responsibilities | Collaborators |
|---|---|
| Hold recipient, sender, lottery, campsite, type, message, timestamp and status (sent or opted out) | Entrant |
| Represent lottery win and loss, owner waitlist, reservation confirmed and reservation cancelled notifications | Lottery |
| Be shown to the entrant as an alert and a push notification | Reservation |
|  | NotificationService |
|  | NotificationLog |
|  | Alert |
|  | PushNotifier |

### Alert

| Responsibilities | Collaborators |
|---|---|
| Represent one notification on the entrant's Alerts screen | Notification |
|  | AlertRepository |
|  | AlertsScreen |

### NotificationLog

| Responsibilities | Collaborators |
|---|---|
| Store a record of every notification, sent or not sent (opted out), for admin review | Notification |
|  | NotificationLogRepository |
|  | NotificationService |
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
| Draw early when the owner asks, and support redraws | WaitingList |
| Save results | LotteryResult |
| Trigger win and loss notifications | LotteryRepository |
|  | NotificationService |
|  | LotteryMonitor |

### LotteryMonitor

| Responsibilities | Collaborators |
|---|---|
| Keep one draw monitor running per unclosed lottery | Lottery |
| Stop monitors that are no longer needed | LotteryDrawService |
|  | OwnerApp |

### NotificationService

| Responsibilities | Collaborators |
|---|---|
| Send lottery win and loss notifications and owner waitlist notifications | Notification |
| Send reservation confirmations and cancellations | Entrant |
| Respect notification preferences | Lottery |
| Record every notification in the admin log | Reservation |
|  | NotificationLog |
|  | NotificationRepository |
|  | NotificationLogRepository |

### ReservationNotices

| Responsibilities | Collaborators |
|---|---|
| Notify the entrant when a reservation is cancelled or rejected | ReservationRecordRepository |
|  | NotificationService |
|  | Reservation |

### PushNotifier

| Responsibilities | Collaborators |
|---|---|
| Show new notifications as Android push notifications and open Alerts when tapped | Notification |
| Remember which notifications were already shown | PushNotificationListener |

### CampsiteQrCode

| Responsibilities | Collaborators |
|---|---|
| Generate a unique QR code linked to a campsite | Campsite |
| Decode a scanned campsite link | CampsiteRepository |
| Open campsite details | CampsiteDetailScreen |
|  | ScanCampsiteScreen |

### DeviceId

| Responsibilities | Collaborators |
|---|---|
| Generate and retain an installation-specific identifier | Entrant profile |
| Identify the user without a username and password | UserRole |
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
| Remove their owner role and profile, cancel their lotteries and upcoming reservations, and delete their campsites and campsite images | OwnerRepository |
| Refuse to remove an admin | CampsiteRepository |
|  | ReservationRecordRepository |
|  | LotteryCancellation |
|  | CampsiteImageStorage |

### EntrantRemovalService

| Responsibilities | Collaborators |
|---|---|
| Delete an entrant's profile | UserAccountRepository |
| Cancel their upcoming reservations and take them off open waiting lists | EntrantRepository |
|  | ReservationRecordRepository |
|  | LotteryWaitlistRemoval |

### Image uploads (CampsiteImageUpload, ProfileImageUpload, CampsiteImageStorage)

| Responsibilities | Collaborators |
|---|---|
| Upload, replace and remove campsite images and entrant profile images | Campsite |
| Download and delete campsite images for admin browsing and removal | Entrant profile |
|  | Admin |
|  | Firebase Storage |

### SharedProfileSaver

| Responsibilities | Collaborators |
|---|---|
| Save shared contact details to both profiles for a user with both roles | EntrantRepository |
|  | OwnerRepository |
|  | Entrant profile |
|  | Owner profile |

### MessageRules

| Responsibilities | Collaborators |
|---|---|
| Validate message text | Message |
| Check who can message about a reservation | Reservation |
| Select and label messages for display | ChatScreen |

### ReviewRules

| Responsibilities | Collaborators |
|---|---|
| Validate ratings and review text | Review |
| Calculate average ratings | ReviewScreen |
|  | AdminReviewsViewModel |

### ReservationFilters

| Responsibilities | Collaborators |
|---|---|
| Sort reservations into active, past and cancelled | Reservation |
|  | MyReservationsScreen |
|  | OwnerReservationsScreen |

### ReserveRules

| Responsibilities | Collaborators |
|---|---|
| Group a win's campsite offers, check the booking period, pick first and last nights, and decide when Reserve is allowed | CampsiteOffer |
| Build the stay summary with nights and price | StayNights |
|  | ReserveScreen |
|  | MyWinsScreen |

### Form validation (LotteryForm, CampsiteValidation, ProfileValidation)

| Responsibilities | Collaborators |
|---|---|
| Validate lottery dates, winner count and capacity | Lottery |
| Validate campsite text, coordinates, occupancy and price | Campsite |
| Validate profile email and phone | Entrant profile |

# Controllers (screens)

### CampsiteDetailsController (CampsiteDetailScreen, CampsiteLotterySection)

| Responsibilities | Collaborators |
|---|---|
| Display campsite details, owner name, available dates, reviews and open lotteries | Campsite |
| Handle joining and leaving a waiting list | CampsiteRepository |
| Open from a scanned QR code | OwnerRepository |
|  | Lottery |
|  | WaitingList |
|  | ReviewRepository |
|  | CampsiteQrCode |

### CampsiteSearchController (CampsitesScreen)

| Responsibilities | Collaborators |
|---|---|
| Collect search text and filters (location, check-in and check-out dates, guests) | Campsite |
| Display matching campsite summaries | CampsiteRepository |

### OwnerCampsiteController (MyCampsitesScreen, RegisterCampsiteScreen, EditCampsiteScreen, OwnerCampsiteDetailScreen)

| Responsibilities | Collaborators |
|---|---|
| Collect and validate campsite details, map location, image and available dates | Campsite |
| Register, update, view and list owned campsites | CampsiteRepository |
| Display or download a campsite QR code | CampsiteImageUpload |
| Display booked dates and the campsite's lotteries, and start an early draw | CampsiteQrCode |
|  | ReservationRecordRepository |
|  | LotteryDrawService |

### LotteryController (LotteriesScreen, LotteryFormScreen, LotteryDetailScreen, SharedLottery)

| Responsibilities | Collaborators |
|---|---|
| Collect and validate lottery configuration, including owners to invite | Lottery |
| Create and update lotteries | LotteryRepository |
| Display lottery status and waiting lists | WaitingList |
| Let invited owners accept or decline, and partner owners change their campsites | OwnerRepository |
| Send waitlist notifications | NotificationService |

### WinsController (MyWinsScreen, ReserveScreen)

| Responsibilities | Collaborators |
|---|---|
| Display each win with its campsites and booking period | CampsiteOffer |
| Let a winner choose a campsite and nights from the free nights | WinsRepository |
| Require acceptance of the campsite rules before reserving | ReserveRules |
| Handle reserving or declining, then show the confirmation | NotificationService |

### ReservationController (MyReservationsScreen, ReservationConfirmationScreen, OwnerReservationsScreen)

| Responsibilities | Collaborators |
|---|---|
| Display entrant and owner reservations | Reservation |
| Handle cancellation and rejection | ReservationRecordRepository |
| Show confirmations and provide downloadable CSV | ReservationFilters |
|  | ReservationCsv |
|  | ReservationNotices |

### NotificationsController (AlertsScreen, SentNotificationsScreen)

| Responsibilities | Collaborators |
|---|---|
| Show the entrant's notifications and the notifications on/off switch | Alert |
| Show the owner the notifications they have sent | AlertRepository |
|  | NotificationRepository |
|  | EntrantRepository |

### ProfileController (ProfileScreen, OwnerProfileScreen, AppPolicyScreen)

| Responsibilities | Collaborators |
|---|---|
| Display and update personal information | EntrantRepository |
| Add, update or remove a profile image | OwnerRepository |
| Delete the entrant profile | ProfileImageUpload |
| Display app policy and guidelines | SharedProfileSaver |
|  | EntrantRemovalService |
|  | PolicySection |

### ReviewController (ReviewScreen, CampsiteReviewSection)

| Responsibilities | Collaborators |
|---|---|
| Accept and display campsite ratings and reviews | Review |
| Validate review input | ReviewRepository |
| Display average ratings | ReviewRules |
|  | Reservation |

### MessageController (ChatScreen)

| Responsibilities | Collaborators |
|---|---|
| Display reservation conversations | Message |
| Validate and send messages between entrants and owners | MessageRepository |
| Record messages for admin review | MessageLogRepository |
|  | MessageRules |
|  | Reservation |

### AdminController (AdminApp and its screens and view models)

| Responsibilities | Collaborators |
|---|---|
| Browse and remove campsites, profiles and campsite images | CampsiteRepository |
| Initiate owner removal | EntrantRepository |
| Display notification and message logs | OwnerRepository |
| Remove ratings and reviews | CampsiteImageStorage |
|  | OwnerRemovalService |
|  | NotificationLogRepository |
|  | MessageLogRepository |
|  | ReviewRepository |

# Persistence

### EntrantRepository, OwnerRepository and UserAccountRepository

| Responsibilities | Collaborators |
|---|---|
| Persist and retrieve profiles, and look up any owner by ID | Entrant profile |
| Read and update role data | Owner profile |
|  | UserRole |
|  | Firebase Firestore |

### CampsiteRepository

| Responsibilities | Collaborators |
|---|---|
| Create, retrieve, update and delete campsites | Campsite |
| Retrieve an owner's campsites | CampsiteOwner |
|  | Firebase Firestore |

### LotteryRepository (and LotteryDocuments)

| Responsibilities | Collaborators |
|---|---|
| Persist lotteries and configuration updates | Lottery |
| Persist waiting-list changes | WaitingList |
| Persist invitations and partner owners' campsites | LotteryResult |
| Persist and retrieve draws and results | LotteryDrawService |
| Provide live lottery updates | Firebase Firestore |

### LotteryCancellation and LotteryWaitlistRemoval

| Responsibilities | Collaborators |
|---|---|
| Close every lottery of a removed owner | OwnerRemovalService |
| Take a removed entrant off open waiting lists | EntrantRemovalService |
|  | LotteryRepository |
|  | Firebase Firestore |

### WinsRepository

| Responsibilities | Collaborators |
|---|---|
| Retrieve an entrant's wins as campsite offers with free nights | Lottery |
| Reserve one campsite from a win, booking each night once | CampsiteOffer |
| Record a declined win | StayNights |
|  | Reservation |
|  | Firebase Firestore |

### ReservationRecordRepository

| Responsibilities | Collaborators |
|---|---|
| Save and retrieve reservations | Reservation |
| Retrieve reservations for an entrant, owner or campsite | Entrant |
| Update reservation status and release booked nights | CampsiteOwner |
|  | Firebase Firestore |

### ReviewRepository

| Responsibilities | Collaborators |
|---|---|
| Save, retrieve and remove ratings and reviews | Review |
|  | Campsite |
|  | Reservation |
|  | Admin |
|  | Firebase Firestore |

### MessageRepository and MessageLogRepository

| Responsibilities | Collaborators |
|---|---|
| Persist, retrieve and observe reservation messages | Message |
| Persist and retrieve message logs | MessageLog |
|  | Reservation |
|  | Firebase Firestore |

### NotificationRepository, NotificationLogRepository and AlertRepository

| Responsibilities | Collaborators |
|---|---|
| Persist and retrieve notifications, by recipient or by sender | Notification |
| Persist and retrieve notification logs | NotificationLog |
| Supply alerts to the entrant UI | NotificationService |
|  | Alert |
|  | Firebase Firestore |
