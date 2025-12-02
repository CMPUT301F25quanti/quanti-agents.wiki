# CRC Cards for QuantiAgents Application

## **Models**

### **Event**

<details>

<summary><b>Event</b></summary>

| **Responsibilities** | **Collaborators** |
|-----------------------|------------------|
| Store event details (title, description, category, dates, location, cost).<br>Maintain event poster image reference and QR code reference.<br>Track registration start and end times and enforce open/closed status.<br>Hold references to organizer, waiting list, selected list, confirmed list, and cancelled list.<br>Update event status (OPEN, CLOSED, CANCELLED).<br>Store optional waiting list cap and expose current count.<br>Hold geolocation requirement flag for join gating.<br>Track if first lottery has been completed. | User<br>Image<br>QRCode<br>GeoLocation<br>RegistrationHistory<br>LotteryResult |

</details>

---

### **User**

<details>

<summary><b>User</b></summary>

| **Responsibilities** | **Collaborators** |
|-----------------------|------------------|
| Store user profile information (name, username, email, phone, password hash).<br>Maintain device ID association for login-free access.<br>Store notification preferences (enabled/disabled).<br>Hold registration history for past event participation.<br>Track user role (USER, ADMIN, ORGANIZER).<br>Store account creation date and last viewed browse timestamp.<br>Provide getters and setters for all profile fields. | DeviceIdManager<br>RegistrationHistory<br>Event<br>Notification |

</details>

---

### **Notification**

<details>

<summary><b>Notification</b></summary>

| **Responsibilities** | **Collaborators** |
|-----------------------|------------------|
| Store notification details (ID, type, recipient, sender, affiliated event).<br>Maintain notification status and details text.<br>Track timestamp and read status.<br>Support different notification types (GOOD, BAD, WARNING, REMINDER).<br>Provide getters and setters for all notification fields. | User<br>Event |

</details>

---

### **LotteryResult**

<details>

<summary><b>LotteryResult</b></summary>

| **Responsibilities** | **Collaborators** |
|-----------------------|------------------|
| Store lottery drawing results (event ID, selected entrant IDs, timestamp).<br>Record when lottery was drawn for audit purposes.<br>Provide getters and setters for lottery result fields. | Event<br>User |

</details>

---

### **QRCode**

<details>

<summary><b>QRCode</b></summary>

| **Responsibilities** | **Collaborators** |
|-----------------------|------------------|
| Store QR code information (ID, encoded value, associated event ID).<br>Link QR codes to events for promotional scanning.<br>Provide getters and setters for QR code fields. | Event |

</details>

---

### **Image**

<details>

<summary><b>Image</b></summary>

| **Responsibilities** | **Collaborators** |
|-----------------------|------------------|
| Store image metadata (image ID, event ID, URI, uploader ID).<br>Support both event posters and general images.<br>Provide getters and setters for image fields. | Event<br>User |

</details>

---

### **GeoLocation**

<details>

<summary><b>GeoLocation</b></summary>

| **Responsibilities** | **Collaborators** |
|-----------------------|------------------|
| Store geolocation data (latitude, longitude, timestamp, user ID, event ID).<br>Track user location when joining event waiting lists.<br>Provide getters and setters for geolocation fields. | User<br>Event |

</details>

---

### **Chat**

<details>

<summary><b>Chat</b></summary>

| **Responsibilities** | **Collaborators** |
|-----------------------|------------------|
| Store group chat information (chat ID, event ID, event name, member IDs).<br>Track chat creation date and last message timestamp.<br>Maintain last read timestamps per user for unread message tracking.<br>Provide getters and setters for chat fields. | Event<br>User<br>Message |

</details>

---

### **Message**

<details>

<summary><b>Message</b></summary>

| **Responsibilities** | **Collaborators** |
|-----------------------|------------------|
| Store message content (message ID, chat ID, sender ID, sender name, text, timestamp).<br>Link messages to chats for group communication.<br>Provide getters and setters for message fields. | Chat<br>User |

</details>

---

### **RegistrationHistory**

<details>

<summary><b>RegistrationHistory</b></summary>

| **Responsibilities** | **Collaborators** |
|-----------------------|------------------|
| Store registration history entries (event ID, user ID, status, registration date).<br>Track user registration status (WAITLIST, SELECTED, CONFIRMED, CANCELLED).<br>Provide getters and setters for registration history fields. | Event<br>User |

</details>

---

### **AdminActionLog**

<details>

<summary><b>AdminActionLog</b></summary>

| **Responsibilities** | **Collaborators** |
|-----------------------|------------------|
| Store immutable audit log entries for admin actions.<br>Record action kind (EVENT, PROFILE, IMAGE), target ID, timestamp, actor device ID, and optional note.<br>Provide read-only access to audit log fields. | User<br>Event<br>Image |

</details>

---

### **UserSummary**

<details>

<summary><b>UserSummary</b></summary>

| **Responsibilities** | **Collaborators** |
|-----------------------|------------------|
| Store minimal user profile summary for admin browsing (user ID, name, username, email).<br>Provide lightweight user representation for list views.<br>Provide getters and setters for summary fields. | User |

</details>

---

### **DeviceIdManager**

<details>

<summary><b>DeviceIdManager</b></summary>

| **Responsibilities** | **Collaborators** |
|-----------------------|------------------|
| Generate and store unique device IDs using UUID.<br>Persist device IDs in SharedPreferences for reuse across app launches.<br>Provide methods to get or create device ID.<br>Support device ID reset for full reset scenarios. | User |

</details>

---

## **Services**

### **EventService**

<details>

<summary><b>EventService</b></summary>

| **Responsibilities** | **Collaborators** |
|-----------------------|------------------|
| Validate and save new events (requires title).<br>Validate and update existing events.<br>Delete events and send notifications to affected users.<br>Retrieve events by ID or get all events (sync and async).<br>Send notifications when events are updated or deleted by organizer.<br>Enforce business logic and validation rules. | EventRepository<br>NotificationService<br>UserService<br>Event<br>Notification<br>User |

</details>

---

### **UserService**

<details>

<summary><b>UserService</b></summary>

| **Responsibilities** | **Collaborators** |
|-----------------------|------------------|
| Create users with validation (name, email, phone) and uniqueness checks.<br>Update user profiles with validation.<br>Delete user profiles and cleanup associated data (events, registration histories).<br>Authenticate users by email/username and password or device ID.<br>Get current user by device ID (sync and async).<br>Get user by ID or get all users.<br>Attach device ID to current user for session management.<br>Validate email format and name requirements.<br>Manage user registration histories. | UserRepository<br>DeviceIdManager<br>EventService<br>RegistrationHistoryService<br>User<br>Event<br>RegistrationHistory |

</details>

---

### **NotificationService**

<details>

<summary><b>NotificationService</b></summary>

| **Responsibilities** | **Collaborators** |
|-----------------------|------------------|
| Save notifications with validation and respect user notification preferences.<br>Update and delete notifications.<br>Mark notifications as read and update badge counts.<br>Retrieve notifications by ID, recipient ID, or get all notifications.<br>Get unread notifications for a recipient.<br>Create notification channel and show system notifications.<br>Update app icon badge counts when notifications are saved or marked read. | NotificationRepository<br>BadgeService<br>UserService<br>Notification<br>User |

</details>

---

### **QRCodeService**

<details>

<summary><b>QRCodeService</b></summary>

| **Responsibilities** | **Collaborators** |
|-----------------------|------------------|
| Validate and save QR codes (requires value and event ID).<br>Validate and update existing QR codes.<br>Delete QR codes by ID.<br>Retrieve QR codes by ID, event ID, or get all QR codes.<br>Enforce business logic and validation rules. | QRCodeRepository<br>QRCode |

</details>

---

### **ImageService**

<details>

<summary><b>ImageService</b></summary>

| **Responsibilities** | **Collaborators** |
|-----------------------|------------------|
| Validate and save images (requires URI).<br>Validate and update existing images.<br>Delete images by ID or by event ID (bulk deletion).<br>Retrieve images by ID or get all images.<br>Enforce business logic and validation rules. | ImageRepository<br>Image |

</details>

---

### **GeoLocationService**

<details>

<summary><b>GeoLocationService</b></summary>

| **Responsibilities** | **Collaborators** |
|-----------------------|------------------|
| Validate and save geolocations (validates coordinate ranges).<br>Validate and update existing geolocations.<br>Delete geolocations by user ID and event ID.<br>Retrieve geolocations by user ID, event ID, or combinations.<br>Validate latitude (-90 to 90) and longitude (-180 to 180) ranges. | GeoLocationRepository<br>GeoLocation |

</details>

---

### **LotteryResultService**

<details>

<summary><b>LotteryResultService</b></summary>

| **Responsibilities** | **Collaborators** |
|-----------------------|------------------|
| Run lottery drawings from waiting list with random selection.<br>Update registration histories to SELECTED status.<br>Sync event lists (remove from waiting, add to selected).<br>Save lottery results and create group chats for events.<br>Send lottery win notifications to selected entrants.<br>Refill canceled slots by drawing replacements from waiting list.<br>Retrieve lottery results by event ID or timestamp.<br>Delete lottery results. | LotteryResultRepository<br>RegistrationHistoryService<br>EventService<br>NotificationService<br>UserService<br>ChatService<br>LotteryResult<br>Event<br>RegistrationHistory<br>Notification |

</details>

---

### **AdminService**

<details>

<summary><b>AdminService</b></summary>

| **Responsibilities** | **Collaborators** |
|-----------------------|------------------|
| Remove events after confirmation with notifications to affected users and organizer.<br>Remove user profiles after confirmation with cleanup.<br>Remove images after confirmation with notifications to organizer if event poster.<br>List all events, profiles, and images for admin browsing.<br>Log all admin actions to audit log.<br>Send notifications when admin deletes events or removes images. | EventService<br>ImageService<br>UserService<br>UserRepository<br>AdminLogRepository<br>NotificationService<br>RegistrationHistoryService<br>DeviceIdManager<br>Event<br>Image<br>User<br>AdminActionLog<br>Notification |

</details>

---

### **ChatService**

<details>

<summary><b>ChatService</b></summary>

| **Responsibilities** | **Collaborators** |
|-----------------------|------------------|
| Create group chats for events when lottery is drawn (with organizer as initial member).<br>Add users to chats when they accept lottery invitations.<br>Send messages to chats and update last message timestamp.<br>Send notifications to chat members when new messages arrive (excluding sender).<br>Get chats by event ID or chat ID (sync and async).<br>Get all chats for a user (where user is a member).<br>Get messages for a chat (sync and async).<br>Set up real-time listeners for messages in chats.<br>Mark messages as read and update last read timestamps.<br>Calculate unread message counts per chat and total across all chats. | ChatRepository<br>MessageRepository<br>UserService<br>NotificationService<br>Chat<br>Message<br>User<br>Notification |

</details>

---

### **LoginService**

<details>

<summary><b>LoginService</b></summary>

| **Responsibilities** | **Collaborators** |
|-----------------------|------------------|
| Authenticate users by email/username and password (sync and async).<br>Authenticate users by device ID (sync and async).<br>Manage login state and cache current user reference.<br>Logout users (clears cached reference).<br>Check if user has active session.<br>Attach device ID to current user for session management. | UserService<br>User |

</details>

---

### **RegistrationHistoryService**

<details>

<summary><b>RegistrationHistoryService</b></summary>

| **Responsibilities** | **Collaborators** |
|-----------------------|------------------|
| Validate and save registration histories (requires status and registration date).<br>Validate and update existing registration histories.<br>Delete registration histories by event ID and user ID.<br>Retrieve registration histories by event ID, user ID, or combinations.<br>Get all registration histories.<br>Enforce business logic and validation rules. | RegistrationHistoryRepository<br>RegistrationHistory |

</details>

---

### **BadgeService**

<details>

<summary><b>BadgeService</b></summary>

| **Responsibilities** | **Collaborators** |
|-----------------------|------------------|
| Update app icon badge count with unread notifications and messages.<br>Set badge count using ShortcutBadger and system notifications.<br>Clear badge when no unread items.<br>Get unread notification count for a user (sync and async).<br>Get unread message count for a user (async).<br>Create badge notification channel.<br>Post system badge notification for Samsung/Android 8+ compatibility. | NotificationService<br>UserService<br>ChatService<br>Notification<br>User |

</details>

---

### **ServiceLocator**

<details>

<summary><b>ServiceLocator</b></summary>

| **Responsibilities** | **Collaborators** |
|-----------------------|------------------|
| Provide lazy initialization and singleton-like access to all services.<br>Manage service instances with application context to avoid memory leaks.<br>Provide methods to get or create service instances.<br>Support service replacement for testing/mocking. | UserService<br>LoginService<br>AdminService<br>EventService<br>ImageService<br>NotificationService<br>RegistrationHistoryService<br>GeoLocationService<br>LotteryResultService<br>QRCodeService<br>ChatService<br>DeviceIdManager |

</details>

---

## **Repositories**

### **FireBaseRepository**

<details>

<summary><b>FireBaseRepository</b></summary>

| **Responsibilities** | **Collaborators** |
|-----------------------|------------------|
| Initialize Firebase Firestore instance.<br>Provide collection references for all entity types (Users, Events, Images, Notifications, etc.).<br>Centralize Firebase configuration and collection names. | FirebaseFirestore<br>CollectionReference |

</details>

---

### **EventRepository**

<details>

<summary><b>EventRepository</b></summary>

| **Responsibilities** | **Collaborators** |
|-----------------------|------------------|
| Perform CRUD operations on Events in Firestore (Create, Read, Update, Delete).<br>Get event by ID (sync and async).<br>Get all events (sync and async).<br>Save, update, and delete events in Firestore.<br>Handle Firestore SDK details and data conversion. | FireBaseRepository<br>Event |

</details>

---

### **UserRepository**

<details>

<summary><b>UserRepository</b></summary>

| **Responsibilities** | **Collaborators** |
|-----------------------|------------------|
| Perform CRUD operations on Users in Firestore.<br>Get user by ID or device ID (sync and async).<br>Get all users (sync and async).<br>Save, update, and delete users in Firestore.<br>Check profile uniqueness (username and email).<br>Handle Firestore SDK details and data conversion. | FireBaseRepository<br>User |

</details>

---

### **NotificationRepository**

<details>

<summary><b>NotificationRepository</b></summary>

| **Responsibilities** | **Collaborators** |
|-----------------------|------------------|
| Perform CRUD operations on Notifications in Firestore.<br>Get notification by ID (sync and async).<br>Get notifications by recipient ID (sync and async).<br>Get unread notifications by recipient ID.<br>Save, update, and delete notifications in Firestore.<br>Handle Firestore SDK details and data conversion. | FireBaseRepository<br>Notification |

</details>

---

### **QRCodeRepository**

<details>

<summary><b>QRCodeRepository</b></summary>

| **Responsibilities** | **Collaborators** |
|-----------------------|------------------|
| Perform CRUD operations on QR Codes in Firestore.<br>Get QR code by ID (sync and async).<br>Get QR codes by event ID.<br>Get all QR codes.<br>Save, update, and delete QR codes in Firestore.<br>Handle Firestore SDK details and data conversion. | FireBaseRepository<br>QRCode |

</details>

---

### **ImageRepository**

<details>

<summary><b>ImageRepository</b></summary>

| **Responsibilities** | **Collaborators** |
|-----------------------|------------------|
| Perform CRUD operations on Images in Firestore.<br>Get image by ID (sync and async).<br>Get all images.<br>Get images by event ID.<br>Save, update, and delete images in Firestore.<br>Delete images by event ID (bulk deletion).<br>Handle Firestore SDK details and data conversion. | FireBaseRepository<br>Image |

</details>

---

### **GeoLocationRepository**

<details>

<summary><b>GeoLocationRepository</b></summary>

| **Responsibilities** | **Collaborators** |
|-----------------------|------------------|
| Perform CRUD operations on Geolocations in Firestore.<br>Get geolocation by user ID and event ID (sync and async).<br>Get geolocations by event ID, user ID, or combinations.<br>Get all geolocations.<br>Save, update, and delete geolocations in Firestore.<br>Handle Firestore SDK details and data conversion. | FireBaseRepository<br>GeoLocation |

</details>

---

### **LotteryResultRepository**

<details>

<summary><b>LotteryResultRepository</b></summary>

| **Responsibilities** | **Collaborators** |
|-----------------------|------------------|
| Perform CRUD operations on Lottery Results in Firestore.<br>Get lottery result by timestamp and event ID.<br>Get lottery results by event ID.<br>Get all lottery results.<br>Save and delete lottery results in Firestore.<br>Handle Firestore SDK details and data conversion. | FireBaseRepository<br>LotteryResult |

</details>

---

### **RegistrationHistoryRepository**

<details>

<summary><b>RegistrationHistoryRepository</b></summary>

| **Responsibilities** | **Collaborators** |
|-----------------------|------------------|
| Perform CRUD operations on Registration Histories in Firestore.<br>Get registration history by event ID and user ID (sync and async).<br>Get registration histories by event ID or user ID.<br>Get all registration histories.<br>Save, update, and delete registration histories in Firestore.<br>Handle Firestore SDK details and data conversion. | FireBaseRepository<br>RegistrationHistory |

</details>

---

### **ChatRepository**

<details>

<summary><b>ChatRepository</b></summary>

| **Responsibilities** | **Collaborators** |
|-----------------------|------------------|
| Perform CRUD operations on Chats in Firestore.<br>Get chat by ID or event ID (sync and async).<br>Get chats by user ID (where user is a member).<br>Save and update chats in Firestore.<br>Handle Firestore SDK details and data conversion. | FireBaseRepository<br>Chat |

</details>

---

### **MessageRepository**

<details>

<summary><b>MessageRepository</b></summary>

| **Responsibilities** | **Collaborators** |
|-----------------------|------------------|
| Perform CRUD operations on Messages in Firestore.<br>Get messages by chat ID (sync and async).<br>Save messages in Firestore.<br>Set up real-time listeners for messages in chats.<br>Handle Firestore SDK details and data conversion. | FireBaseRepository<br>Message |

</details>

---

### **AdminLogRepository**

<details>

<summary><b>AdminLogRepository</b></summary>

| **Responsibilities** | **Collaborators** |
|-----------------------|------------------|
| Append admin action logs to audit trail.<br>Store immutable audit entries for admin actions.<br>Handle audit log persistence. | FireBaseRepository<br>AdminActionLog |

</details>

---

### **ProfilesRepository**

<details>

<summary><b>ProfilesRepository</b></summary>

| **Responsibilities** | **Collaborators** |
|-----------------------|------------------|
| Manage admin-side index of user profiles for browsing.<br>List all user profiles (UserSummary objects).<br>Save or replace user summaries in local storage (SharedPreferences).<br>Handle JSON serialization/deserialization of profiles. | UserSummary<br>SharedPreferences |

</details>

---

## **UI Components**

### **Activities**

#### **MainActivity**

<details>

<summary><b>MainActivity</b></summary>

| **Responsibilities** | **Collaborators** |
|-----------------------|------------------|
| Serve as primary navigation hub for the application.<br>Manage navigation drawer and fragment switching.<br>Handle user authentication state and redirect to login if needed.<br>Support both admin and entrant user roles with different menu options.<br>Update app icon badge counts.<br>Request notification permissions for Android 13+.<br>Navigate to different fragments based on menu selection. | LoginService<br>UserService<br>BadgeService<br>DeviceIdManager<br>All UI Fragments |

</details>

---

#### **LoginActivity**

<details>

<summary><b>LoginActivity</b></summary>

| **Responsibilities** | **Collaborators** |
|-----------------------|------------------|
| Handle user login with email/username and password.<br>Support "Remember Me" functionality.<br>Navigate to MainActivity on successful login.<br>Show error messages for invalid credentials.<br>Handle device-based authentication. | LoginService<br>UserService |

</details>

---

#### **SignUpActivity**

<details>

<summary><b>SignUpActivity</b></summary>

| **Responsibilities** | **Collaborators** |
|-----------------------|------------------|
| Handle user registration with validation.<br>Check username and email uniqueness.<br>Navigate to MainActivity on successful signup.<br>Show error messages for validation failures or duplicate credentials. | UserService |

</details>

---

#### **SplashActivity**

<details>

<summary><b>SplashActivity</b></summary>

| **Responsibilities** | **Collaborators** |
|-----------------------|------------------|
| Check if user is logged in on app startup.<br>Attempt device-based authentication.<br>Navigate to MainActivity if logged in, LoginActivity if not.<br>Handle cold start authentication flow. | LoginService<br>DeviceIdManager |

</details>

---

#### **EditProfileActivity**

<details>

<summary><b>EditProfileActivity</b></summary>

| **Responsibilities** | **Collaborators** |
|-----------------------|------------------|
| Display and edit user profile information (name, email, phone).<br>Validate input before saving.<br>Update user profile via UserService.<br>Show success/error messages.<br>Navigate back on successful update. | UserService<br>User |

</details>

---

#### **AdminDashboardActivity**

<details>

<summary><b>AdminDashboardActivity</b></summary>

| **Responsibilities** | **Collaborators** |
|-----------------------|------------------|
| Provide admin navigation hub.<br>Manage admin-specific fragments and navigation.<br>Display admin dashboard with access to all admin features. | AdminService<br>All Admin Fragments |

</details>

---

#### **ManageEventsActivity**

<details>

<summary><b>ManageEventsActivity</b></summary>

| **Responsibilities** | **Collaborators** |
|-----------------------|------------------|
| Display list of events for admin management.<br>Allow admin to browse and manage events.<br>Navigate to event management fragments. | AdminService<br>EventService |

</details>

---

#### **ManageProfilesActivity**

<details>

<summary><b>ManageProfilesActivity</b></summary>

| **Responsibilities** | **Collaborators** |
|-----------------------|------------------|
| Display list of user profiles for admin management.<br>Allow admin to browse and manage profiles.<br>Navigate to profile management fragments. | AdminService<br>UserService |

</details>

---

#### **ManageImagesActivity**

<details>

<summary><b>ManageImagesActivity</b></summary>

| **Responsibilities** | **Collaborators** |
|-----------------------|------------------|
| Display list of images for admin management.<br>Allow admin to browse and manage images.<br>Navigate to image management fragments. | AdminService<br>ImageService |

</details>

---

#### **ManageNotificationsActivity**

<details>

<summary><b>ManageNotificationsActivity</b></summary>

| **Responsibilities** | **Collaborators** |
|-----------------------|------------------|
| Display notification logs for admin review.<br>Allow admin to browse sent notifications.<br>Navigate to notification browsing fragments. | AdminService<br>NotificationService |

</details>

---

#### **ManageEventInfoHostActivity**

<details>

<summary><b>ManageEventInfoHostActivity</b></summary>

| **Responsibilities** | **Collaborators** |
|-----------------------|------------------|
| Host viewpager for managing event information tabs.<br>Display different views (list, user details) for event management.<br>Navigate between event info management fragments. | EventService<br>ManageEventInfoPagerAdapter |

</details>

---

### **Fragments**

#### **BrowseEventsFragment**

<details>

<summary><b>BrowseEventsFragment</b></summary>

| **Responsibilities** | **Collaborators** |
|-----------------------|------------------|
| Display all available events for browsing.<br>Allow users to filter and search events.<br>Handle event selection and navigation to event details.<br>Show event posters and basic information.<br>Support swipe-to-refresh for event list updates. | EventService<br>ImageService<br>BrowseEventsAdapter<br>ViewEventDetailsFragment |

</details>

---

#### **MyEventFragment**

<details>

<summary><b>MyEventFragment</b></summary>

| **Responsibilities** | **Collaborators** |
|-----------------------|------------------|
| Display user's registered events organized by status (Waiting, Selected, Confirmed, Past).<br>Allow users to accept/decline lottery invitations.<br>Allow users to leave waiting lists.<br>Navigate to event details.<br>Show empty states for each tab. | EventService<br>RegistrationHistoryService<br>LotteryResultService<br>MyEventsAdapter<br>MyEventsViewModel |

</details>

---

#### **SingleEventFragment**

<details>

<summary><b>SingleEventFragment</b></summary>

| **Responsibilities** | **Collaborators** |
|-----------------------|------------------|
| Display detailed view of a single event.<br>Show event poster, description, dates, location, cost.<br>Allow users to join or leave waiting list.<br>Show current waiting list count.<br>Handle geolocation requirement validation. | EventService<br>ImageService<br>GeoLocationService<br>RegistrationHistoryService |

</details>

---

#### **ViewEventDetailsFragment**

<details>

<summary><b>ViewEventDetailsFragment</b></summary>

| **Responsibilities** | **Collaborators** |
|-----------------------|------------------|
| Display comprehensive event details.<br>Show event poster, full description, all dates, location, cost, capacity.<br>Display waiting list, selected, and confirmed lists.<br>Allow navigation to related features (QR code scanning, chat). | EventService<br>ImageService<br>UserService |

</details>

---

#### **CreateEventFragment**

<details>

<summary><b>CreateEventFragment</b></summary>

| **Responsibilities** | **Collaborators** |
|-----------------------|------------------|
| Allow organizers to create new events.<br>Collect event details (title, description, dates, location, cost, capacity).<br>Handle poster image upload.<br>Generate QR code for event.<br>Validate event creation form.<br>Save event via EventService. | EventService<br>ImageService<br>QRCodeService<br>UserService |

</details>

---

#### **ManageEventsFragment**

<details>

<summary><b>ManageEventsFragment</b></summary>

| **Responsibilities** | **Collaborators** |
|-----------------------|------------------|
| Display list of events organized by current user.<br>Show total event count.<br>Allow organizers to show QR code, manage event info, or delete events.<br>Navigate to event management screens.<br>Handle event deletion with confirmation. | EventService<br>QRCodeService<br>RegistrationHistoryService<br>NotificationService<br>ManageEventsAdapter |

</details>

---

#### **ManageEventInfoFragment**

<details>

<summary><b>ManageEventInfoFragment</b></summary>

| **Responsibilities** | **Collaborators** |
|-----------------------|------------------|
| Allow organizers to edit event information.<br>Update event details (title, description, dates, location, cost, capacity).<br>Update event poster image.<br>Handle geolocation requirement toggle.<br>Save changes via EventService. | EventService<br>ImageService<br>UserService |

</details>

---

#### **ManageEventInfoListFragment**

<details>

<summary><b>ManageEventInfoListFragment</b></summary>

| **Responsibilities** | **Collaborators** |
|-----------------------|------------------|
| Display list of entrants for an event (waiting, selected, confirmed, cancelled).<br>Show entrant details and registration status.<br>Allow organizers to view entrant information.<br>Support filtering by status. | EventService<br>UserService<br>RegistrationHistoryService<br>ManageEventInfoUserAdapter |

</details>

---

#### **ProfileFragment**

<details>

<summary><b>ProfileFragment</b></summary>

| **Responsibilities** | **Collaborators** |
|-----------------------|------------------|
| Display current user's profile information.<br>Show registration history and lottery outcomes.<br>Allow navigation to edit profile.<br>Display notification preferences.<br>Allow users to delete their profile. | UserService<br>RegistrationHistoryService<br>EventService |

</details>

---

#### **NotificationCenterFragment**

<details>

<summary><b>NotificationCenterFragment</b></summary>

| **Responsibilities** | **Collaborators** |
|-----------------------|------------------|
| Display all notifications for current user.<br>Show unread badge count.<br>Allow users to mark notifications as read.<br>Support swipe-to-refresh for notification updates.<br>Navigate to related events when notification is clicked.<br>Show empty state when no notifications. | NotificationService<br>UserService<br>EventService<br>BadgeService<br>NotificationCenterAdapter |

</details>

---

#### **ScanQRCodeFragment**

<details>

<summary><b>ScanQRCodeFragment</b></summary>

| **Responsibilities** | **Collaborators** |
|-----------------------|------------------|
| Scan QR codes using device camera.<br>Decode QR code values and retrieve associated event.<br>Navigate to event details when QR code is scanned.<br>Handle camera permissions.<br>Show quick access to recently scanned events. | QRCodeService<br>EventService<br>QRQuickAccessAdapter |

</details>

---

#### **ChatFragment**

<details>

<summary><b>ChatFragment</b></summary>

| **Responsibilities** | **Collaborators** |
|-----------------------|------------------|
| Display messages for a specific chat.<br>Allow users to send messages.<br>Show real-time message updates.<br>Mark messages as read when viewed.<br>Display sender names and timestamps.<br>Show unread message indicators. | ChatService<br>UserService<br>MessageAdapter |

</details>

---

#### **MessagesFragment**

<details>

<summary><b>MessagesFragment</b></summary>

| **Responsibilities** | **Collaborators** |
|-----------------------|------------------|
| Display list of all chats for current user.<br>Show chat names (event names), last message preview, and timestamps.<br>Show unread message counts per chat.<br>Navigate to individual chat when clicked.<br>Show empty state when no chats. | ChatService<br>UserService<br>ChatListAdapter |

</details>

---

#### **AdminBrowseEventsFragment**

<details>

<summary><b>AdminBrowseEventsFragment</b></summary>

| **Responsibilities** | **Collaborators** |
|-----------------------|------------------|
| Display list of all events for admin browsing.<br>Allow admin to filter and search events.<br>Navigate to event deletion with confirmation.<br>Show event details in list view. | AdminService<br>EventService<br>AdminEventAdapter |

</details>

---

#### **AdminBrowseProfilesFragment**

<details>

<summary><b>AdminBrowseProfilesFragment</b></summary>

| **Responsibilities** | **Collaborators** |
|-----------------------|------------------|
| Display list of all user profiles for admin browsing.<br>Allow admin to filter and search profiles.<br>Navigate to profile deletion with confirmation.<br>Show user summary information. | AdminService<br>UserService<br>AdminProfileAdapter |

</details>

---

#### **AdminBrowseOrganizersFragment**

<details>

<summary><b>AdminBrowseOrganizersFragment</b></summary>

| **Responsibilities** | **Collaborators** |
|-----------------------|------------------|
| Display list of all organizers for admin browsing.<br>Allow admin to filter and search organizers.<br>Navigate to organizer profile management.<br>Show organizer summary information. | AdminService<br>UserService<br>ProfileAdapter |

</details>

---

#### **AdminBrowseImagesFragment**

<details>

<summary><b>AdminBrowseImagesFragment</b></summary>

| **Responsibilities** | **Collaborators** |
|-----------------------|------------------|
| Display list of all uploaded images for admin browsing.<br>Show image previews.<br>Allow admin to filter and search images.<br>Navigate to image deletion with confirmation.<br>Show image metadata (event ID, uploader). | AdminService<br>ImageService<br>AdminImageAdapter |

</details>

---

#### **AdminBrowseNotificationsFragment**

<details>

<summary><b>AdminBrowseNotificationsFragment</b></summary>

| **Responsibilities** | **Collaborators** |
|-----------------------|------------------|
| Display notification logs for admin review.<br>Show all sent notifications with sender, recipient, type, timestamp.<br>Allow admin to filter notifications.<br>Show notification details and content. | AdminService<br>NotificationService<br>NotificationAdapter |

</details>

---

### **Adapters**

#### **BrowseEventsAdapter**

<details>

<summary><b>BrowseEventsAdapter</b></summary>

| **Responsibilities** | **Collaborators** |
|-----------------------|------------------|
| Bind event data to RecyclerView items for browsing.<br>Display event posters, titles, dates, and basic info.<br>Handle item click events to navigate to event details.<br>Load and display event images. | Event<br>Image<br>ImageService |

</details>

---

#### **MyEventsAdapter**

<details>

<summary><b>MyEventsAdapter</b></summary>

| **Responsibilities** | **Collaborators** |
|-----------------------|------------------|
| Bind user's events to RecyclerView items organized by status.<br>Display event information and current status.<br>Handle accept/decline actions for lottery invitations.<br>Handle leave waiting list actions.<br>Navigate to event details on click. | Event<br>RegistrationHistory<br>EventService<br>RegistrationHistoryService |

</details>

---

#### **ManageEventsAdapter**

<details>

<summary><b>ManageEventsAdapter</b></summary>

| **Responsibilities** | **Collaborators** |
|-----------------------|------------------|
| Bind organizer's events to RecyclerView items.<br>Display event information and management options.<br>Handle QR code display, event info management, and event deletion actions.<br>Navigate to management screens. | Event<br>EventService<br>QRCodeService |

</details>

---

#### **ManageEventInfoUserAdapter**

<details>

<summary><b>ManageEventInfoUserAdapter</b></summary>

| **Responsibilities** | **Collaborators** |
|-----------------------|------------------|
| Bind entrant data to RecyclerView items for event management.<br>Display entrant names, emails, and registration status.<br>Show entrant information organized by status (waiting, selected, confirmed, cancelled). | User<br>RegistrationHistory<br>UserService |

</details>

---

#### **NotificationCenterAdapter**

<details>

<summary><b>NotificationCenterAdapter</b></summary>

| **Responsibilities** | **Collaborators** |
|-----------------------|------------------|
| Bind notifications to RecyclerView items.<br>Display notification type, status, details, and timestamp.<br>Show read/unread indicators.<br>Handle notification click to navigate to related event.<br>Handle mark as read actions. | Notification<br>Event<br>NotificationService<br>EventService |

</details>

---

#### **MessageAdapter**

<details>

<summary><b>MessageAdapter</b></summary>

| **Responsibilities** | **Collaborators** |
|-----------------------|------------------|
| Bind messages to RecyclerView items for chat display.<br>Display message text, sender name, and timestamp.<br>Show message alignment based on sender (current user vs others).<br>Handle real-time message updates. | Message<br>User |

</details>

---

#### **ChatListAdapter**

<details>

<summary><b>ChatListAdapter</b></summary>

| **Responsibilities** | **Collaborators** |
|-----------------------|------------------|
| Bind chats to RecyclerView items for messages list.<br>Display chat name (event name), last message preview, and timestamp.<br>Show unread message counts.<br>Handle chat click to navigate to chat fragment. | Chat<br>Message<br>ChatService |

</details>

---

#### **QRQuickAccessAdapter**

<details>

<summary><b>QRQuickAccessAdapter</b></summary>

| **Responsibilities** | **Collaborators** |
|-----------------------|------------------|
| Bind recently scanned events to RecyclerView items.<br>Display quick access to events scanned via QR codes.<br>Handle item click to navigate to event details. | Event<br>QRCode |

</details>

---

#### **AdminEventAdapter**

<details>

<summary><b>AdminEventAdapter</b></summary>

| **Responsibilities** | **Collaborators** |
|-----------------------|------------------|
| Bind events to RecyclerView items for admin browsing.<br>Display event information for admin review.<br>Handle event deletion actions with confirmation. | Event<br>AdminService |

</details>

---

#### **AdminProfileAdapter**

<details>

<summary><b>AdminProfileAdapter</b></summary>

| **Responsibilities** | **Collaborators** |
|-----------------------|------------------|
| Bind user profiles to RecyclerView items for admin browsing.<br>Display user summary information (name, username, email).<br>Handle profile deletion actions with confirmation. | UserSummary<br>AdminService |

</details>

---

#### **AdminImageAdapter**

<details>

<summary><b>AdminImageAdapter</b></summary>

| **Responsibilities** | **Collaborators** |
|-----------------------|------------------|
| Bind images to RecyclerView items for admin browsing.<br>Display image previews and metadata.<br>Handle image deletion actions with confirmation. | Image<br>AdminService |

</details>

---

#### **NotificationAdapter**

<details>

<summary><b>NotificationAdapter</b></summary>

| **Responsibilities** | **Collaborators** |
|-----------------------|------------------|
| Bind notifications to RecyclerView items for admin review.<br>Display notification details (sender, recipient, type, content, timestamp).<br>Show notification logs for audit purposes. | Notification<br>User |

</details>

---

#### **ProfileAdapter**

<details>

<summary><b>ProfileAdapter</b></summary>

| **Responsibilities** | **Collaborators** |
|-----------------------|------------------|
| Bind user profiles to RecyclerView items.<br>Display user summary information.<br>Handle profile selection and navigation. | UserSummary<br>User |

</details>

---

#### **EventAdapter**

<details>

<summary><b>EventAdapter</b></summary>

| **Responsibilities** | **Collaborators** |
|-----------------------|------------------|
| Bind events to RecyclerView items.<br>Display event information in list format.<br>Handle event selection and navigation. | Event<br>Image |

</details>

---

#### **ImageAdapter**

<details>

<summary><b>ImageAdapter</b></summary>

| **Responsibilities** | **Collaborators** |
|-----------------------|------------------|
| Bind images to RecyclerView items.<br>Display image previews and metadata.<br>Handle image selection. | Image |

</details>

---

#### **ManageEventInfoPagerAdapter**

<details>

<summary><b>ManageEventInfoPagerAdapter</b></summary>

| **Responsibilities** | **Collaborators** |
|-----------------------|------------------|
| Manage ViewPager tabs for event information management.<br>Switch between list view and user details view.<br>Handle fragment lifecycle for pager tabs. | ManageEventInfoListFragment<br>ManageEventInfoFragment |

</details>

---

### **ViewModels**

#### **MyEventsViewModel**

<details>

<summary><b>MyEventsViewModel</b></summary>

| **Responsibilities** | **Collaborators** |
|-----------------------|------------------|
| Manage UI state for MyEventFragment.<br>Load user's events organized by status.<br>Provide LiveData for events in each status category.<br>Handle background data loading.<br>Update UI when events change. | EventService<br>RegistrationHistoryService<br>UserService<br>Event<br>RegistrationHistory |

</details>

---

#### **AdminEventsViewModel**

<details>

<summary><b>AdminEventsViewModel</b></summary>

| **Responsibilities** | **Collaborators** |
|-----------------------|------------------|
| Manage UI state for admin event browsing.<br>Load all events for admin review.<br>Provide LiveData for events list.<br>Handle filtering and searching.<br>Update UI when events change. | AdminService<br>EventService<br>Event |

</details>

---

## **Other Components**

### **App**

<details>

<summary><b>App</b></summary>

| **Responsibilities** | **Collaborators** |
|-----------------------|------------------|
| Application class that provides global ServiceLocator instance.<br>Initialize application-wide services.<br>Provide access to ServiceLocator for activities and fragments. | ServiceLocator |

</details>

---

### **constant**

<details>

<summary><b>constant</b></summary>

| **Responsibilities** | **Collaborators** |
|-----------------------|------------------|
| Define constant values used throughout the application.<br>Store collection names for Firestore.<br>Define enums for EventStatus, UserRole, NotificationType, EventRegistrationStatus.<br>Provide centralized constant definitions. | All Classes |

</details>

---

