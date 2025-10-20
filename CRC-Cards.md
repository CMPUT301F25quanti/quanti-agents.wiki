# System CRC Cards Overview

## **Entrant**
<details>
<summary><b>Entrant</b></summary>

| **Responsibilities** | **Collaborators** |
|-----------------------|------------------|
| Join and leave event waiting lists | Event |
| View available events and event details | WaitingList |
| Provide and update personal profile info (name, email, phone) | NotificationSystem |
| Receive notifications about lottery results (win or lose) | Profile |
| Accept or decline event invitations | Organizer |
| View registration history and lottery outcomes |  |
| Delete profile if no longer using app |  |

</details>

---

## **Organizer**
<details>
<summary><b>Organizer</b></summary>

| **Responsibilities** | **Collaborators** |
|-----------------------|------------------|
| Create and publish new events | Event |
| Set registration periods and event capacity | WaitingList |
| Generate promotional QR codes for events | NotificationSystem |
| View entrants on waiting list | LotterySystem |
| Enable or disable geolocation requirement | Admin |
| Upload or update event posters |  |
| Trigger lottery sampling and send invitations |  |
| Draw replacement entrants when cancellations occur |  |
| Export final attendee list as CSV |  |
| Send notifications to entrants (chosen, waiting, cancelled) |  |

</details>

---

## **Administrator**
<details>
<summary><b>Administrator</b></summary>

| **Responsibilities** | **Collaborators** |
|-----------------------|------------------|
| Remove inappropriate or outdated events | Event |
| Remove entrant or organizer profiles when necessary | Organizer |
| Manage uploaded images | Entrant |
| Browse events and profiles for moderation | NotificationSystem |
| Review notification logs sent by organizers | ImageStorage |
| Enforce app policy and remove violators |  |

</details>

---

## **Event**
<details>
<summary><b>Event</b></summary>

| **Responsibilities** | **Collaborators** |
|-----------------------|------------------|
| Store event details (name, description, time, place, cost, etc.) | Organizer |
| Maintain event poster image and QR code link | WaitingList |
| Track registration start and end times | QRCodeManager |
| Hold references to organizer, entrants, and confirmed attendees | ImageStorage |
| Update event status (open, closed, full, cancelled) | LotterySystem |

</details>

---

## **WaitingList**
<details>
<summary><b>WaitingList</b></summary>

| **Responsibilities** | **Collaborators** |
|-----------------------|------------------|
| Store list of entrants who expressed interest | Entrant |
| Allow entrants to join or leave list | Event |
| Provide count of total entrants | LotterySystem |
| Support random sampling for lottery draws | NotificationSystem |
| Replace withdrawn or declined entrants |  |
| Communicate updates to organizers and entrants |  |

</details>

---

## **LotterySystem**
<details>
<summary><b>LotterySystem</b></summary>

| **Responsibilities** | **Collaborators** |
|-----------------------|------------------|
| Randomly select entrants from the waiting list | WaitingList |
| Handle declined invitations and redraw replacements | NotificationSystem |
| Ensure fair selection process | Organizer |
| Record selection results for transparency | Entrant |
| Notify organizer and selected entrants of results |  |

</details>

---

## **NotificationSystem**
<details>
<summary><b>NotificationSystem</b></summary>

| **Responsibilities** | **Collaborators** |
|-----------------------|------------------|
| Send notifications to entrants and organizers | Entrant |
| Handle event invites, lottery results, and updates | Organizer |
| Allow users to opt in/out of certain notifications | Administrator |
| Log all sent notifications for admin review | LotterySystem |

</details>

---

## **QRCodeManager**
<details>
<summary><b>QRCodeManager</b></summary>

| **Responsibilities** | **Collaborators** |
|-----------------------|------------------|
| Generate QR codes for event links | Event |
| Allow scanning of promotional QR codes | Organizer |
| Retrieve event details from scanned code | Entrant |
| Handle code validation and error handling |  |

</details>

---

## **ImageStorage**
<details>
<summary><b>ImageStorage</b></summary>

| **Responsibilities** | **Collaborators** |
|-----------------------|------------------|
| Store and manage uploaded event poster images | Organizer |
| Allow organizers to update or delete posters | Administrator |
| Provide admin ability to remove inappropriate images | Event |
| Integrate with Firebase storage |  |

</details>

---

## **Profile**
<details>
<summary><b>Profile</b></summary>

| **Responsibilities** | **Collaborators** |
|-----------------------|------------------|
| Hold entrant personal information | Entrant |
| Support editing or deletion of data | Event |
| Display past registration history | NotificationSystem |
| Sync with device-based identification system |  |

</details>

---

## **GeolocationService (Optional)**
<details>
<summary><b>GeolocationService (Optional)</b></summary>

| **Responsibilities** | **Collaborators** |
|-----------------------|------------------|
| Verify entrant’s device location when joining waiting list | Entrant |
| Display entrant location on map for organizers | Organizer |
| Ensure privacy rules are followed | Event |

</details>

---

## **FirebaseIntegration**
<details>
<summary><b>FirebaseIntegration</b></summary>

| **Responsibilities** | **Collaborators** |
|-----------------------|------------------|
| Store all app data including users, events, and waiting lists | Event |
| Support real-time updates for check-ins and selections | Organizer |
| Sync across devices securely | Entrant |
| Integrate with NotificationSystem for updates | NotificationSystem |

</details>

---

## **DeviceIdentifier**
<details>
<summary><b>DeviceIdentifier</b></summary>

| **Responsibilities** | **Collaborators** |
|-----------------------|------------------|
| Identify entrants based on device ID | Profile |
| Allow login-free participation for users | Entrant |
| Link device ID to user profile securely |  |

</details>

---

## **RegistrationManager**
<details>
<summary><b>RegistrationManager</b></summary>

| **Responsibilities** | **Collaborators** |
|-----------------------|------------------|
| Transition entrants between pending, accepted, declined, cancelled | Entrant |
| Flag non-responders by deadline and request organizer confirmation to cancel | Organizer |
| Inform LotterySystem when a slot frees up and trigger new invite | Event |
| Coordinate notifications for replacements | WaitingList |
| Notify new entrants via NotificationSystem | LotterySystem |
| Sync state with FirebaseIntegration | FirebaseIntegration |

</details>
