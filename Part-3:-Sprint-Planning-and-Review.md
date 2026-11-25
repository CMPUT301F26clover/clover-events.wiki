# Sprint 1:  Oct 20-25

## Planning Meeting
### User stories planned and assigned (with estimated time cost). User stories were broken down into smaller pieces, based on risk level.

- Abdisal1: Design the owner lottery data model (Lottery, LotteryResult, WaitingEntry) and the repository interface (US 02.04.01, 02.04.05) (estimated time: 3 hours)
- Bushra-chohan & Duop: Entrant profile and device identification (US 01.07.03, 01.09.01) (estimated time: 3 hours)
- Rishan-98: Campsite model, campsite repository, My Campsites and Register Campsite screens (US 02.01.01, 02.03.01) (estimated time: 5 hours)
- Seonheum: Admin screens and bottom navigation bar (US 03.01.01, 03.04.01, 03.05.01) (estimated time: 5 hours)
- Sean: Firebase / Firestore setup and GitHub project setup (estimated time: 2 hours)

## Sprint Retrospective
**What went well?**
We agreed on a shared structure early: a repository interface with an in-memory Temp version and a Firestore version, so every screen can be built and tested before Firestore is connected.

**What could be improved?**
Our setup problems cost time: the app package name did not match `google-services.json`, and teammates had different Android Studio / Gradle plugin versions. We should agree on the tool versions at the start of a sprint.

## Sprint Review
**Work completed**
- Models for campsites, entrants, alerts and waiting entries
- Repository interfaces with Temp versions
- Profile screen, My Campsites screen, Register Campsite screen and the admin bottom bar

**Work not completed**
- Owner lottery data model, device identification and Firebase / Firestore setup couldn't be completed for the time being.

**Current system state**
The app builds and runs with sample data. The admin and entrant screens can be viewed.

# Sprint 2: Oct 26 - 31

## Planning Meeting
### User stories planned and assigned (with estimated time cost)

- Abdisal1: Lottery form with registration period, booking period and number of winners, including validation (US 02.04.01, 02.04.03, 02.04.04, 02.04.05) (estimated time: 8 hours)
- Sean: Draw service that selects winners and records results (US 02.04.05, 02.05.01) (estimated time: 6 hours)
- Duop: Entrants able to join/leave waiting list (US 01.02.01/02) (estimated time: 4 hours)
- Rishan-98: Entrant campsite list and campsite details screens (US 01.01.04, 01.01.05) (estimated time: 5 hours)
- Bushra-chohan: Firestore entrant repository (estimated time: 3hours)
- Seonheum: Admin browse and remove screens (estimated time: 4 hours)

### Sprint Retrospective
**What went well?**
The lottery rules (registration open or closed, can edit, waitlist full) live in the `Lottery` model, so they are easy to unit test and the screens stay simple.

**What could be improved?**
The draw is not truly automatic yet; it runs when the owner opens the Lotteries tab.

## Sprint Review
**Work completed**
- Entrant able to join/leave waiting list
- Draw service, tested for exact winner counts and for fewer entrants than winners
- Campsite list and detail screens

**Work not completed**
- Automatic draw that runs when the app is closed
- Date picker for the lottery form

**Current system state**
- An owner can create & update a campsite.

# Sprint 3: Nov 1 - 6

## Planning Meeting
### User stories planned and assigned (with estimated time cost)

- Abdisal1: Waitlist screen with live updates, total count and empty message (US 02.09.01) (estimated time: 4 hours)
- Sean: Optional waitlist capacity and multiple campsites per lottery (US 02.04.07, 02.04.02) (estimated time: 4 hours)
- Duop :Entrant able to delete profile(estimated time: 4 hours)
- Bushra-chohan: Unit tests, intent tests, UML class diagram, updated backlog and storyboards (estimated time: 8 hours)
- Seonheum: Their assigned stories (estimated time: 5 hours)

### Sprint Retrospective
**What went well?**
We could build the whole entrant section on sample data without waiting for Firestore. The tests run without a network because they use the Temp repositories.

**What could be improved?**
We should post planned new files in the group chat before writing them. Our code was also written without compiling on every change, so more errors showed up at the end.

### Sprint Review
**Work completed**
See all issues with the half-way-checkpoint-completed tag for details on all completed user stories by this point.

**Work not completed**
- Automatic draw at closing time (US 02.05.01)
- QR code generation and download (US 02.02.01)
- Owner reservation screens and messaging (US 02.07.01-02.07.03, 02.08.01, 02.12.01)
- Sent-notification repositories

**Current system state**
The admin section has a bottom bar with Campsites, Profiles and Images, and everything in it works on sample data. There is KDoc on the model classes and public methods, unit tests for the model and control classes, and intent tests for the lottery form and waitlist.

# Sprint 4: Reading Week (Nov 10-17)

## Planning Meeting
### User stories planned and assigned (with estimated time cost)

#### MERGE ASAP
Abdisalan
- finish whatever and push branch so we can merge ASAP

## Plan
- entrants and campsite owner role will be default and open to anyone through their profile screen to switch between views
- admin role will be hard coded into database (can test and debug this only with firestore access)
- use admin screen navigation bar as default navigation method across all screens (general template for consistency)
- QR code implementation (delegate to 1 or 2 people)
- *** add issues from course website (recently updated) ***

### Entrant
- User stories:
  - Current and past reservations screens (01.06.01 and 01.06.02) - Bushra
  - Filter campsite by location/date/guests and view those (01.01.02 and 01.01.03) - Sean
  - Make sure notifications actually push to device when win and lose lottery (01.03.01, 01.03.02) - TBD
  - Viewing available dates after winning campsite (01.04.01) - TBD
  - Pick and choose which campsites to reserve and dates to reserve (from alerts screen) (01.04.02) - TBD
  - Ability to decline reservation after winning lottery (01.04.03) - TBD
  - Receive confirmation of reservation (of closed lottery) (01.05.01) - TBD
  - Receive reservations by notification/downloadable CSV - TBD
    - put this under alerts by your confirmed reservation

### Campsite Owner
- User stories:
  - Finish campsite details: tags, map location, promo image (02.01.02) - Rishan
  - View currently booked dates for my campsite (02.06.01) - Rishan
  - View active, past, and cancelled reservations (02.07.01, 02.07.02, 02.07.03) - Rishan
  - Reject a reservation (02.08.01) - Rishan
  - Entrants confirm they read campsite rules before reserving (02.11.01) - Rishan
  - Message a user reserving my campsite (02.12.01) - Rishan
  - List multiple campsites in one lottery (02.04.02) - Abdisalan
  - Optionally cap waitlist size (02.04.07) - Abdisalan
  - System automatically draws winners after registration ends (02.05.01) - Abdisalan
  - Send notifications to waitlisted entrants (02.10.01) - Abdisalan
  - View notifications I have sent (02.10.02) - Abdisalan

### Admin
- Jace
  - 

# Sprint 5: Nov 18-24
## Planning Meeting
### Scope division

Sean: Details, Filtering and QR code behavior 
- #30 : provide complete campsite details
- #4 : campsite filtering 
- #5 : view filtered campsites 
- #33 : generate QR code 
- #27 : discover campsite by scanning 

Abdisalan: Notification Behavior
- BLOCKER#42 : Automatically draw lottery winners
- #11 : Receive a winning notification
- #12 : Receive a losing notification
- #25 : Opt out of notifications
- #49 : Notify a lottery waitlist
- #50 : View sent notifications
- #60 : Inspect notification logs
- #101 : Receive device push notifications

Duop: Multi-lottery, policy-enforcement, Entrant side invitation behavior
- #109 : Collaborate on a multi-owner lottery
- #51 : Accept campsite rules before booking
- #16 : View reservation confirmation (Can be moved to Engineer D)
- #13 : View dates available to a winner 
- #14 : Choose among multiple lottery wins 
- #15 : Decline a winning opportunity 

Rishan: Reservation Behavior
- #18 : View my active reservations
- #19 : View my reservation history
- #20 : Cancel my reservation
- #17 : Receive and download reservation confirmation
- #21 : Receive and download cancellation confirmation
- #43 : View booked dates
- #44 : View active owner reservations
- #45 : View past owner reservations
- #46 : View cancelled owner reservations
- #47 : Reject a reservation

Bushra: Social/Interactive Behavior 
- #104 : Message a campsite owner
- #52 : Message a reserving entrant
- #62 : Inspect owner-to-entrant messages
- #28 : Rate a campsite
- #103 : Review a campsite

Jace: Admin Behavior 
- #102 : Manage my profile image
- #54 : Remove an entrant profile
- #59 : Remove a campsite owner
- #58 : Browse uploaded images
- #55 : Remove uploaded images
- #61 : Use multiple roles with one admin profile
- #26 : Read app policies and guidelines
