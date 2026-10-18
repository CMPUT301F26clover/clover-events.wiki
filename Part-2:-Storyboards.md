# Storyboard Sequences

## Entrant

### 1. Navigating the app
**User stories:** US 01.09.01, 01.07.03, 01.08.01, 01.10.01, 01.11.01

The app opens on the campsite search page, since the entrant is identified by their device and there is no login. From the bottom navigation bar the entrant can move to My Reservations, Alerts and Profile. The Profile screen is where the entrant edits their personal information, manages the notification opt-out, and finds the app policy and Delete profile.

<img width="900" alt="Navigation bar storyboard" src="https://github.com/user-attachments/assets/2c8027a5-1f74-4cc1-aa84-d21d10176964" />

### 2. Search, filter and join a waitlist
**User stories:** US 01.01.01, 01.01.02, 01.01.03, 01.01.04, 01.01.05, 01.01.06, 01.02.01

The entrant opens the filter dialog, applies filters, and sees the filtered list of campsites. Tapping a campsite opens its details, where Join waitlist asks for a confirmation. If the campsite has no active lottery, the join button is shown as disabled.

<img width="900" alt="Campsite storyboard" src="https://github.com/user-attachments/assets/fdb3e320-a4d3-4d30-9955-5a0b05c34be5" />

### 3. Scan a QR code
**User stories:** US 01.12.01, 01.01.05

From the search page the entrant opens the QR scanner and scans a campsite's promotional QR code. A successful scan opens that campsite's details.

<img width="700" alt="QR Code storyboard" src="https://github.com/user-attachments/assets/8352673f-b282-41ac-97cc-4f94e85ff7ed" />

### 4. Win the lottery and reserve
**User stories:** US 01.03.01, 01.03.02, 01.04.01, 01.04.02, 01.04.03, 01.05.01, 02.11.01

The Alerts screen shows the lottery results. On a win, the entrant taps Reserve to open the Reserve screen. There they choose a campsite and available dates, confirm they have read the campsite rules and policies, and then Reserve or Decline.

<img width="900" alt="Alerts and Reserve Storyboard" src="https://github.com/user-attachments/assets/4f958d89-d8c2-4fbb-bc39-ec1bb23a3a2f" />

### 5. My reservations
**User stories:** US 01.06.01, 01.06.02, 01.07.01, 01.02.02, 01.13.01

The entrant switches between the Active, Past and Waitlist tabs. Active reservations can be cancelled, completed stays can be rated from the Past tab, and waitlists can be left from the Waitlist tab (with a confirmation popup).

<img width="900" alt="Reservations story board" src="https://github.com/user-attachments/assets/529c3e78-9f70-421f-9ff4-1eb79cfcf7b6" />

## Campsite Owner

### 1. Navigating the app
**User stories:** US 02.03.01, 02.04.06, 02.07.01, 02.10.02

The owner's bottom navigation bar has four tabs: Campsites, Lotteries, Reservations and Alerts. Campsites lists the owner's campsites, Lotteries lists their lotteries, Reservations shows reservations on their campsites, and Alerts shows the notifications they have sent.

<img width="900" alt="Owner navigation bar storyboard" src="https://github.com/user-attachments/assets/0d4df16e-f506-41fd-a366-fdc3dd1ab390" />

### 2. Register and edit a campsite
**User stories:** US 02.01.01, 02.01.02, 02.01.03, 02.01.04, 02.02.01, 02.06.01

From My Campsites the owner taps Add campsite, fills in the registration form and publishes it. Opening a campsite shows its details, booked dates and generated QR code. Edit Campsite opens the same form prefilled, and Save Changes updates the listing.

<img width="900" alt="Register and edit campsite storyboard" src="https://github.com/user-attachments/assets/f8eba172-5026-4cd4-a8f5-25a3cbb5a867" />

### 3. Create and manage a lottery
**User stories:** US 02.04.01, 02.04.02, 02.04.03, 02.04.04, 02.04.05, 02.04.06, 02.04.07, 02.05.01, 02.09.01

The owner creates a lottery for one or more campsites, setting the registration period, booking period, number of winners and an optional waitlist capacity. The new lottery appears in the Lotteries list. Opening it shows the waitlist of entrants, and Edit Lottery opens the form prefilled. Winners are drawn automatically when registration closes.

<img width="900" alt="Create and manage lottery storyboard" src="https://github.com/user-attachments/assets/7bbb9335-2b81-4bac-a056-7776e4efabca" />

### 4. Manage reservations
**User stories:** US 02.07.01, 02.07.02, 02.07.03, 02.08.01, 02.12.01

The owner switches between the Active, Past and Cancelled reservation tabs. An active reservation can be rejected, which moves it to Cancelled, or the owner can message the entrant who reserved.


<img width="900" alt="Manage reservations storyboard" src="https://github.com/user-attachments/assets/9db86aca-e8f5-483e-8b10-c96e02d663ff" />

## Admin

### Browse and moderate
**User stories:** US 03.01.01, 03.02.01, 03.03.01, 03.04.01, 03.05.01, 03.06.01, 03.07.01, 03.08.01, 03.11.01, 03.12.01

The admin moves between four tabs: Campsites, Profiles, Images and Logs. On Campsites, tapping Remove opens a confirmation popup, and confirming removes the campsite. Profiles and Images work the same way: the admin browses them and removes one with the same popup. The Profiles screen has Entrants and Owners tabs, so owners who violate app policy can be removed. The Logs screen has a Notifications tab and a Messages tab, showing everything owners have sent. The admin can also switch to the owner and entrant views from their own profile.

<img width="900" alt="Admin storyboard" src="https://github.com/user-attachments/assets/2006d2bd-81a5-47d4-87d2-e683b230286b" />

