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
