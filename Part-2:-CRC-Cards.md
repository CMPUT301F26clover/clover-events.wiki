# Actors

### User

| Responsibilities | Collaborators |
|---|---|
| Hold device ID, name, email, phone, profile image, role | Entrant |
| Update personal information | CampsiteOwner |
| Know whether notifications are enabled; opt out | Admin |
|  | UserRepository |
|  | ImageAsset |

### Entrant

| Responsibilities | Collaborators |
|---|---|
| Join and leave a waiting list | WaitingList |
| Accept or decline a lottery win; choose campsite and dates in a multi-campsite lottery | Lottery |
| View active and past reservations | LotteryResult |
| Cancel a reservation | Reservation |
| Rate a campsite | Rating |
| Delete own profile | Campsite |
|  | Notification |
|  | UserRepository |

### CampsiteOwner

| Responsibilities | Collaborators |
|---|---|
| Register, update, view, and list own campsites | Campsite |
| Create and update lottery listings: period, registration, booking, winners, waitlist cap | Lottery |
| View booked dates; view active, past, and cancelled reservations | AvailabilitySchedule |
| Reject a reservation | Reservation |
| Message an entrant who reserved | Message |
| Send notifications to waitlisted entrants | NotificationService |

### Admin

| Responsibilities | Collaborators |
|---|---|
| Browse and remove campsites, profiles, and images | Campsite |
| Remove owners who violate policy | User |
| Review logs of notifications and owner messages | CampsiteOwner |
| Also act as owner and/or entrant | Entrant |
|  | ImageAsset |
|  | NotificationLog |
|  | Message |

# Domain Model

### Campsite

| Responsibilities | Collaborators |
|---|---|
| Hold name, description/amenities, location, max occupancy, price, tags, rules, cancellation policy, owner, promo image | CampsiteOwner |
| Compute average rating | GeoLocation |
| Provide summary and detail views | ImageAsset |
| Own its availability schedule | Policy |
| Hold a unique QR code reference | Rating |
|  | AvailabilitySchedule |
|  | QRCodeService |

### GeoLocation

| Responsibilities | Collaborators |
|---|---|
| Store latitude, longitude, and address text | Campsite |
| Calculate distance to a point for filtering and map view | CampsiteSearch |

### Policy

| Responsibilities | Collaborators |
|---|---|
| Hold campsite rules and cancellation policy text | Campsite |
| Track whether an entrant acknowledged it before reserving | Reservation |
| Provide the app-wide policy and guidelines | Entrant |

### AvailabilitySchedule

| Responsibilities | Collaborators |
|---|---|
| Store available date ranges set by the owner | Campsite |
| Mark dates booked or released as reservations are made, cancelled, or rejected | Reservation |
| Report which dates are open for a given range | Lottery |
|  | Entrant |

### Lottery

| Responsibilities | Collaborators |
|---|---|
| Hold one or more campsites, registration period, booking period, winner count, optional waitlist capacity | Campsite |
| Track state: open, drawn, booking, closed | WaitingList |
| Validate and apply owner updates | LotteryDrawService |
| Reject joins past capacity or outside the registration period | CampsiteOwner |
| Reselect/redraw a lottery | |

### WaitingList

| Responsibilities | Collaborators |
|---|---|
| Hold entries (entrant, timestamp) for one lottery | Lottery |
| Add and remove entrants; enforce capacity | Entrant |
| Provide the list to the owner | CampsiteOwner |

### LotteryResult

| Responsibilities | Collaborators |
|---|---|
| Record an entrant's outcome (won, lost) and response (pending, accepted, declined) | Lottery |
| Offer bookable campsites and dates to a winner | Entrant |
| Handle a decline | AvailabilitySchedule |

### Reservation

| Responsibilities | Collaborators |
|---|---|
| Hold entrant, campsite, dates, guests, status (active, past, cancelled, rejected), policy acknowledgement | Entrant |
| Be created only after the entrant confirms the rules | Campsite |
| Cancel (entrant) or reject (owner) and release the dates | Policy |
| Trigger confirmation and cancellation notices | AvailabilitySchedule |
| Export itself as CSV | NotificationService |
|  | ReservationExporter |

### Rating

| Responsibilities | Collaborators |
|---|---|
| Hold score, optional comment, entrant, and campsite | Entrant |
|  | Campsite |

### Message

| Responsibilities | Collaborators |
|---|---|
| Hold sender, recipient, reservation, text, and timestamp | CampsiteOwner |
| Be loggable for admin review | Entrant |
|  | Reservation |
|  | Admin |

### Notification

| Responsibilities | Collaborators |
|---|---|
| Hold recipient, type (win, lose, confirmation, cancellation, owner message), text, timestamp, read state | Entrant |
|  | NotificationLog |

### ImageAsset

| Responsibilities | Collaborators |
|---|---|
| Hold storage path, uploader, and type (promo or profile) | Campsite |
| Be removable by an admin | User |
|  | Admin |
|  | ImageRepository |

# Services

### LotteryDrawService

| Responsibilities | Collaborators |
|---|---|
| Automatically draw N random winners when registration ends | Lottery |
| Create LotteryResult records for winners and losers | WaitingList |
| Trigger win and lose notifications | LotteryResult |
| Open the booking period for winners | NotificationService |

### NotificationService

| Responsibilities | Collaborators |
|---|---|
| Send push or in-app notifications, respecting each user's opt-out | Notification |
| Log every notification | User |
|  | NotificationLog |

### NotificationLog

| Responsibilities | Collaborators |
|---|---|
| Store sent notifications for owner and admin review | Notification |
|  | CampsiteOwner |
|  | Admin |

### CampsiteSearch

| Responsibilities | Collaborators |
|---|---|
| Search campsites by text | CampsiteRepository |
| Filter by location, date, and number of guests | GeoLocation |
| Return the filtered list | AvailabilitySchedule |
|  | Campsite |

### QRCodeService

| Responsibilities | Collaborators |
|---|---|
| Generate a unique QR code for a campsite | Campsite |
| Decode a scanned code to a campsite ID and open its details with the join option | CampsiteRepository |

### ReservationExporter

| Responsibilities | Collaborators |
|---|---|
| Produce a downloadable CSV of a reservation or cancellation | Reservation |

### DeviceIdentityService

| Responsibilities | Collaborators |
|---|---|
| Identify the user by device ID and create a profile on first launch | UserRepository |
| Resolve the user's role (entrant, owner, admin) | User |

# Controllers

### CampsiteDetailsController

| Responsibilities | Collaborators |
|---|---|
| Load and display a campsite's details, rating, map location, and availability | Campsite |
| Show whether the campsite has an active lottery | CampsiteRepository |
| Handle the join waiting list action from the details screen | Lottery |
| Handle the leave waiting list action if the entrant has already joined | WaitingList |
| Open the details screen when a promotional QR code is scanned | Entrant |
| Pass a new campsite rating to the entrant for saving | QRCodeService |
|  | GeoLocation |
|  | AvailabilitySchedule |
|  | Rating |

### LotteryController

| Responsibilities | Collaborators |
|---|---|
| Collect and validate the owner's lottery form: campsites, registration period, booking period, number of winners, optional waitlist capacity | Lottery |
| Create and update lottery listings | LotteryRepository |
| Display a lottery's status and its waiting list to the owner | WaitingList |
| Show a winner's available dates and campsites | LotteryResult |
| Handle the winner's choice to reserve or decline | CampsiteOwner |
| Require the entrant to confirm the campsite rules before the reservation is finalized | Entrant |
|  | Reservation |
|  | Policy |
|  | AvailabilitySchedule |
|  | NotificationService |

# Persistence

### Repository Layer

*UserRepository, CampsiteRepository, LotteryRepository, ReservationRepository, ImageRepository*

| Responsibilities | Collaborators |
|---|---|
| Create, read, update, and delete domain objects in Firebase (Firestore and Storage) | Firebase |
| Provide real-time listeners for status updates | All domain classes |
| Hide Firebase behind interfaces so the backend can be replaced | UI controllers |