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
Finish the assigned stories agreed upon in Sprint 4. 

# Sprint 6: Nov 25-30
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

