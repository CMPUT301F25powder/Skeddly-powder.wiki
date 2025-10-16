# Event

| Responsibilities | Collaborators |
| ---------------- | ------------- |
| Allow users (entrant) to register/deregister into the WaitingList (add/remove a ticket) | User
| Track location, start and end of registration dates, type of event, other event details, etc | Location
| Allow special users (organizer + admin) to manage and modify said details | Ticket
| Be able to generate a QR code that links to this event | WaitingList
| Track tickets (waiting list) and draw random tickets to participant list | ParticipantList
| Allow removing participants from either lists, and drawing new ones to ParticipantList |
| Has an event poster image |
| Create notifications and push to inbox selected participants | Notification

# User

| Responsibilities | Collaborators |
| ---------------- | ------------- |
| Designate access to areas of the app based on permissions stored within the class (Make this an enum?) | Event
| Sign up for events using tickets | Ticket
| Accept/Decline invitation to participate in an event. | Location
| Scan QR Codes to go to event page | WaitingList
| Store history of events that were registered for. | ParticipantList
| Host/Post events (if organizer / admin) | Inbox
| Monitor event registration progress (organizer / admin) |
| Administrate the app (if administrator) |
| Store information such as name, email, and phone number. Allow editing of said information. |

# Location

| Responsibilities | Collaborators |
| ---------------- | ------------- |
| Use Latitude and Longitude to track a real-life location | Event
| | Ticket

# Ticket

| Responsibilities | Collaborators |
| ---------------- | ------------- |
| Track an entrant's entry into an event | Event
| Track metadata such as location, date and time of the ticket cast | User
| | Location

# WaitingList

| Responsibilities | Collaborators |
| ---------------- | ------------- |
| Track all signed up users (via tickets) and allow random selection | Event
| Allows removing user from list | User
| Monitor progress of invites being accepted | Ticket
| Produce a final list of signed up users |

# ParticipantList

| Responsibilities | Collaborators |
| ---------------- | ------------- |
| Tracks the final list of participants in an event | Event
| Allow removing and adding user from list | User
| Allow exporting to csv |

# Notification

| Responsibilities | Collaborators |
| ---------------- | ------------- |
| Stores information of a notification to be shown on screen | User
| Allow user to accept / decline invitation to event |

# Inbox

| Responsibilities | Collaborators |
| ---------------- | ------------- |
| Store list of notifications | Notification
| Allow user to dismiss them and admins/organizer to push notifications to users | User

# Database

| Responsibilities | Collaborators |
| ---------------- | ------------- |
| Interact with Firestore to store data about users, events, notifications, etc | User
| Abstract details of using Firestore into a simple usable class | Event
| Notify listeners when information is updated in the database | Inbox


**NOTE1: Many database instances could be instantiated (ex. one for users, events, notifications, etc).

**NOTE2: Depending on actual implementation needs, database could be inherited from and extended per the needs of each type of stored data (users, events, notifications).
