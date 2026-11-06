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
- Lottery list and detail screens

**Work not completed**
- Automatic draw that runs when the app is closed
- Date picker for the lottery form

**Current system state**
An entrant can join a lottery for a campsite, and winners can be drawn.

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
