# Sprints

<details>
<summary>Sprint 1 -- 2025-10-22 - 2025-10-29</summary>

**Finish by 2025-10-29**

## TLDR
Make sure to read details below in [Activites](#activities) section.

Abbas
- Profile (UI)
- Individual Notification (UI)
- User (Business)
- Notification (Business)

Adam
- LoginActivity (UI)
- Firebase auth, database connectivity (Misc)

Ezra
- Home (UI)
- Tools (UI)
- Event History (UI)
- Single Event Object (UI)

Jacky
- MainActivity (UI)
- GenericPopup (UI)
- Ticket (Business)

Jonathan
- Inbox (UI)
- Event (Business)
- WaitingList (Business)
- ParticipantList (Business)
- Inbox (Business)

Leigh
- Event View (UI)
- Create/Edit Event View (UI)
- PersonalInformationEdit (UI)
- Location (Business)

## Activities

What do we need?
- XML
- UML
- Does not have to be perfect, as long as all the info and buttons, etc are there, design can be easily done later
- Intent testing (as much as you can, for now it may be very limited which is ok)

---

- Activities
    - LoginActivity -- Adam
    - MainActivity -- Jacky
        - Hosts all the fragments and has the nav bar at the bottom

- Fragments
    - Home -- Ezra
    - Event View -- Leigh
    - Create/Edit event view -- Leigh
    - Inbox -- Jonathan
    - Profile -- Abbas
    - Personal Information Edit -- Leigh
    - Tools -- Ezra
    - Event history -- Ezra

---

Not fragments (just need XML for these):
- Misc XML
    - On the home page, single event object -- Ezra (event.xml)
    - Individual Notification -- Abbas (notification.xml)
    - GenericPopup -- Jacky (genericpopup.xml)

## Model/Business Classes

What do we need?
- The class itself
- Unit Tests
- UML

Unit tests, UML, etc
- Event -- Jonathan
- User -- Abbas
- Location -- Leigh
- Ticket -- Jacky
- WaitingList -- Jonathan
- ParticcipantList -- Jonathan
- Notification (not necessarily push for now) -- Abbas
- Inbox -- Jonathan
- Database (authentication, storing data) -- Adam

## Misc Tasks
- Firebase auth, database connectivity -- Adam

</details>


<details>
<summary>Sprint 2 -- 2025-10-29 - 2025-11-05</summary>

**Finish by Nov 5 before next meeting.**

**If you work on something with someone, when you commit, make sure to [Co-Author](https://docs.github.com/en/pull-requests/committing-changes-to-your-project/creating-and-editing-commits/creating-a-commit-with-multiple-authors) those who you worked with!**

## @everyone tasks
- Maintaining UML
- JavaDocs
- Tests on as much as we can

---

## Creating Events

### Assigned
- Jacky
- Ezra

### How to test it?
- The create event view instantiates an event object and places it in the db with the proper information
- QR Code -- either you can scan a qr code in the camera app of your phone and it automatically opens the app to the event OR we need to add a qr code scan button to the home screen and scan it there

### Relevant Stories
- As an organizer I want to create a new event and generate a unique promotional QR code that links to the event description and event poster in the app.
    - As an organizer, I want to set a registration period.
    - As an organizer I want to OPTIONALLY limit the number of entrants who can join my waiting list.
    - As an organizer I want to set the system to sample a specified number of attendees to register for the event.

---

## Seeing the events and joining/leaving them

### Assigned
- Adam
- Abbas
- Jonathan

### How to test it?
- All the events in the database show up on the homepage
- Proper privilage assignment (edit button shows up as appropriate)
- Join and leave button works and updates accordingly

### Relevant Stories
- As an entrant, I want to be able to see a list of events that I can join the waiting list for.
    - Joining Events:
        - As an entrant, I want to join the waiting list for a specific event
        - As an entrant, I want to leave the waiting list for a specific event
        - As an entrant, I want to be able to be sign up for an event by from the event details.
        - As an entrant, I want another chance to be chosen from the waiting list if a selected user declines an invitation to sign up.
            - The sign up period has to be over, someone has to decline the invitation that is sent, and then someone from the wait list has to be sampled (organizer presses sample again)
    - Info of an event:
        - As an entrant, I want to know how many total entrants are on the waiting list for an event.
        - As an entrant, I want to be informed about the criteria or guidelines for the lottery selection process.

---

## Seeing the participants of an event

### Assigned
- Jacky
- Ezra
- Abbas


### How to test it?
- Maintain the waitinglist stuff in the db, get the fragments working that show this info

### Relevant Stories
- As an organizer I want to view the list of entrants who joined my event waiting list.
- As an organizer I want to view a list of all chosen entrants who are invited to apply.
- As an organizer I want to see a list of all the cancelled entrants.
- As an organizer I want to see a final list of entrants who enrolled for the event.
- As an organizer I want to cancel entrants that did not sign up for the event

---

## Notifications

### Assigned:
- Jonathan
- Leigh

### How to test it?
- Create a test button, click it and see if you can send a notification to someone
- See if the receiver can click accept/deny and then that result is forwarded to the sender (have a textview that updates)
- Make sure that notification is stored in the inbox

### Relevant Stories
- As an organizer I want to send a notification to chosen entrants to sign up for events. (This is the notification that they "won" the lottery).
    - As an entrant, I want to receive notification when I am chosen to participate from the waiting list (when I "win" the lottery)
    - As an entrant, I want to be able to accept the invitation to register/sign up when chosen to participate in an event.
    - As an entrant, I want to be able to decline an invitation when chosen to participate in an event.
    - As an entrant, I want to receive notification of when I am not chosen on the app (when I "lose" the lottery)

---

## Personal Information

### Assigned
- Adam (already been worked on since last week)

### How to test it?
- Does it show up in the database?
- Does the app UI get updated?

### Relevant Stories
- As an entrant, I want to provide my personal information such as name, email and optional phone number in the app
    - Login activity
- As an entrant, I want to update information such as name, email and contact information on my profile
    - Personal Information Edit Screen

---

Misc Tasks
- Rename files and organize (Jacky)

</details>


<details>
<summary>Sprint 3 -- 2025-11-05 - 2025-11-12</summary>

**Finish up unfinished tasks from Sprint 2.**

- After Friday, review codebase and identify portions that can be refactored
- We need a good starting point for PP4

Remaining half of the user stories to be discussed at a later date.

</details>

<details>
<summary>Sprint 4 -- 2025-11-19 - 2025-11-26</summary>

**Finish by Nov 26 (before next meeting)**

We need to reserve the rest of the time from Nov 26th to Dec 1st to debug, write missing javadoc, do unit tests, and finish up UML.

There are 4 categories of stories remaining. Notifications, Notifications (UI Related), Organizer (Misc), and Administrator (Tools Screen).

## Summary

Abbas
- [Notifications](#notifications-1)
- [Administrator (Tools Screen)](#administrator-tools-screen)

Adam
- [Administrator (Tools Screen)](#administrator-tools-screen)
- As an entrant, I want to filter events based on my interests and availability.

Ezra
- [Organizer (Misc)](#organizer-misc)

Jacky
- [Notifications](#notifications-1)

Jonathan
- [Notifications](#notifications-1)
- As an entrant, I want to delete my profile if I no longer wish to use the app.
    - Can delete references using Firebase function.

Leigh
- [Notifications (UI Related)](#notifications-ui-related)


## Details

### Notifications

#### Assigned
- Abbas
- Jacky
- Jonathan

#### Tasks
- Overhaul to store and retrieve notifications via queries
- Send notifications by simply adding to the collection and set recipient to the correct user id

#### Related Stories:
- As an entrant, I want to receive notification when I am chosen to participate from the waiting list (when I "win" the lottery)
- As an entrant, I want to receive notification of when I am not chosen on the app (when I "lose" the lottery)
- As an entrant, I want to opt out of receiving notifications from organizers and admins
- As an entrant, I want to be able to accept the invitation to register/sign up when chosen to participate in an event.
- As an entrant, I want to be able to decline an invitation when chosen to participate in an event.
- As an entrant, I want another chance to be chosen from the waiting list if a selected user declines an invitation to sign up.
- As an organizer, I want to be able to draw a replacement applicant from the pooling system when a previously selected applicant cancels or rejects the invitation.
- As an organizer, I want to send a notification to chosen entrants to sign up for events. (This is the notification that they "won" the lottery.)

---

### Notifications (UI Related)

#### Assigned
- Leigh

#### Tasks
- UI needs additions to be able to send general notifications to people on the waiting list and final list (maybe some kind of popup?)

#### Related Stories
- As an organizer I want to send notifications to all entrants on the waiting list
- As an organizer I want to send notifications to all selected entrants
- As an organizer I want to send a notification to all cancelled entrants

---

### Organizer (Misc)

#### Assigned
- Ezra

#### Tasks
- Map FAB on the Participants page
- Shows a map and places pins as indicated by all the ticket objects

#### Related Stories
- As an organizer I want to see on a map where entrants joined my event waiting list from.
- As an organizer I want to export a final list of entrants who enrolled for the event in CSV format.

---

### Administrator (Tools Screen)

#### Assigned
- Abbas
- Adam

#### Tasks
- Hook up the Tools section for admins with the needed functionality

#### Related Stories
- As an administrator, I want to be able to browse events.
- As an administrator, I want to be able to browse profiles.
- As an administrator, I want to be able to browse images that are uploaded so I can remove them if necessary.
- As an administrator, I want to be able to remove events.
- As an administrator, I want to be able to remove profiles.
- As an administrator I want to remove organizers that violate app policy.
- As an administrator, I want to be able to remove images.
- As an administrator, I want to review logs of all notifications sent to entrants by organizers.

</details>

<details>
<summary>Sprint 5 -- 2025-11-26 - 2025-12-01</summary>

**Finish by this Friday night. Try to reserve weekend for UML & Tests.**

## Assignments

### Abbas
- Event History
- Only show joinable events on the home screen
    - Event history and my events can show all of them

### Adam
- Filtering Events
- Event View Info Screen Updates
    - What is the registration period?
    - Categories run off the side of the screen if too long
- When you edit an event, if you click home on the nav bar, it doesn't work

### Jacky
- Push Notifications & Firebase Functions

### Jonathan
- Send Notifications in Participants

### Ezra
- Export CSV
- Event Title runs off the side of the screen
- An outline around view info on an event card
- Create Event Overhaul
    - Why can I not create an event?

### Leigh
- Notification settings UI
- Animations when navigating between fragments and areas of the app

</details>
