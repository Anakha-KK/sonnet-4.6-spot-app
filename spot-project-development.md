# Spot — Project Development Document

---

## 1. Overview

Organizing a tennis game can be a real hassle — but with **Spot**, it's a breeze. Whether you have a private court or prefer booking at a sports centre, Spot helps you easily set up matches, manage players, and take care of all the details.

Create groups, share invites via WhatsApp, and handle everything from scheduling dates to deciding who brings the balls and drinks. While we're starting with tennis, Spot's versatile design means it can be adapted for other sports and activities in the future.

> **Mission:** With Spot, you can focus on playing while we take care of the rest. Let's make tennis scheduling simple and fun!

---

## 2. Product Vision

| Attribute | Detail |
|-----------|--------|
| **Initial Focus** | Tennis match organisation |
| **Future Scope** | Adaptable to other sports and group activities |
| **Key Value Prop** | Remove scheduling friction from recreational sport |
| **Primary Sharing Channel** | Mobile native sharing (WhatsApp, SMS, Email, etc.) |

---

## 3. User Stories & Requirements

### 3.1 Group Management

**User Story:**
> As a user, I want to be able to create and manage multiple groups, so that I can organise different sets of tennis matches with different people.

**Acceptance Criteria:**
- Users can create a group with a unique name and description.
- Users can join multiple groups.
- Group owners can edit and delete their groups.

---

### 3.2 Group Sharing

**User Story:**
> As a group owner, I want to share a link to my group via WhatsApp, email, SMS, etc. (the mobile device sharing protocols), so that others can easily join the group.

**Acceptance Criteria:**
- Group owners can generate a unique, shareable link.
- Users can join the group by clicking the link and registering on the app.

---

### 3.3 Location Management

**User Story:**
> As a group member with a location, I want to add my location details, so that others know where the matches will be held.

**Acceptance Criteria:**
- Users can add a location with name, address, and optional What3Words location.
- Users can specify the type of location (e.g., court).
- Users can edit and delete their location details.

---

### 3.4 Game Scheduling

**User Story:**
> As a location owner, I want to set available dates and start times for games, so that group members can choose when they can play.

**Acceptance Criteria:**
- Location owners can select one or multiple dates and start times for games.
- Location owners can set a participant limit for each event.
- Notifications are sent to group members to select their available dates and times.

---

### 3.5 Availability & Notifications

**User Story:**
> As a group member, I want to be notified of upcoming games and indicate my availability, so that I can join matches that fit my schedule.

**Acceptance Criteria:**
- Group members receive notifications about new game dates and times.
- Members can respond with their availability on a first-come, first-served basis.
- Members can request a change in the scheduled start time.

---

### 3.6 Confirmation & Backup

**User Story:**
> As a location owner, I want to confirm the participants for a game and manage a backup list, so that the game can proceed even if someone drops out.

**Acceptance Criteria:**
- Location owners can confirm primary participants.
- Additional members are placed on a backup list.
- Location owners can extend the number of participants if needed.

---

### 3.7 Responsibility Assignment

**User Story:**
> As a confirmed participant, I want to volunteer to bring beer or tennis balls, so that everyone knows who is responsible for what.

**Acceptance Criteria:**
- Confirmed participants can volunteer for specific responsibilities.
- Location owners can preset these responsibilities if desired.

---

## 4. Feature Summary Matrix

| # | Feature | Owner | Key Behaviour |
|---|---------|-------|---------------|
| 3.1 | Group Management | User | Create, edit, delete groups; join multiple |
| 3.2 | Group Sharing | Group Owner | Shareable link via native mobile share sheet |
| 3.3 | Location Management | Group Member | Add court/venue with address & What3Words |
| 3.4 | Game Scheduling | Location Owner | Multi-date selection, participant limits, notifications |
| 3.5 | Availability & Notifications | Group Member | Push notifications, first-come availability, time-change requests |
| 3.6 | Confirmation & Backup | Location Owner | Confirm squad, backup list, extend capacity |
| 3.7 | Responsibility Assignment | Confirmed Participant | Volunteer for balls/drinks; owner can preset |

---

## 5. Key Entities

```
User
 ├── creates/joins → Group
 │    └── has many → Members (Users)
 ├── owns → Location
 │    └── hosts → Event
 │         ├── has → AvailabilityResponse (per Member)
 │         ├── has → ParticipantList (confirmed + backup)
 │         └── has → ResponsibilityAssignment (balls, drinks, etc.)
 └── receives → Notification
```

---

## 6. Non-Functional Considerations

- **Mobile-first** — native share sheet integration required (iOS & Android).
- **Real-time notifications** — push or in-app alerts for scheduling changes.
- **Extensibility** — data model should not be tennis-specific; sport/activity should be configurable per group.
- **Privacy** — shareable links should be revocable; group membership visible only to members.

---

## 7. Open Questions

1. Is there a maximum group size?
2. How far in advance can events be scheduled?
3. Should backup list members receive automated notifications when a spot opens?
4. Will the app support recurring game schedules (e.g., every Sunday at 10am)?
5. What authentication method will be used for new users joining via invite link?

---

*Document version: 0.1 — Initial requirements capture*
