# CondoCare (CondoManagement)

An Android app for running a small condominium. The owner (or the building's admin office) manages rooms, links tenants to rooms, issues bills, checks payment slips, posts announcements and handles repair requests. Tenants see their bills, pay by uploading a transfer slip, report things that need fixing and read announcements.

It's written in Kotlin with Jetpack Compose (Material 3) and uses Firebase for everything on the server side: Firebase Authentication for accounts and Cloud Firestore for the data. There is no separate backend server.

## Demo video

A screen recording of the app is in this Google Drive folder: [CondoCare demo](https://drive.google.com/drive/folders/11dXj0GDek1RoH8-irtT5akt28_rGW7XB)

## How it works

### Roles

Every account has a `role` field in Firestore.

- `tenant`: the default for every new sign-up.
- `owner` or `admin`: the condo owner or admin office. There is no sign-up form for this role. You make an account an owner by changing its `role` in the `users` collection in the Firebase console.

When the app starts, `MainActivity` checks whether someone is already signed in (`AuthViewModel.restoreSession()`), loads their profile from Firestore and opens the right home screen:

```
not signed in  ──> LoginScreen  <──>  RegisterScreen
signed in, role owner/admin ──> ManageRoomsScreen (admin app)
signed in, any other role   ──> DashboardScreen (tenant app)
```

### Sign up and log in

- **Register**: username (3 to 20 characters, `a-z 0-9 _ .`), email and a password of at least 6 characters. The app first checks that the username isn't taken, creates the Firebase Auth account, then writes the profile to `users/{uid}` and a lookup entry to `usernames/{username}` in one batch. If the Firestore write fails, it signs the half-made account out so the user doesn't end up logged in without a profile.
- **Log in**: with either the email or the username. For a username, the app looks up the email in `usernames/{username}` and then signs in with Firebase Auth.
- The session is kept by Firebase, so the user stays logged in after closing the app until they log out.

### Getting a tenant into a room

A new account isn't attached to any room. The owner links them:

1. The owner adds a room (room number, tower, floor, monthly rent). It starts as `available`.
2. The tenant registers and tells the owner their username.
3. The owner opens the room and enters that username. The app finds the user, then in one batch sets the room's `tenantUid`, `username` and `status = occupied`, sets the user's `roomId`, and updates `usernames/{username}`.
4. Moving a tenant out clears those fields again and puts the room back to `available`.

A room can't be deleted while it has a tenant or has any bills.

### Bills and payments

```
owner adds bill ──> pending ──tenant uploads slip──> under_review ──owner approves──> paid
                                                          │
                                                    owner rejects (with reason)
                                                          v
                                                      rejected ──tenant uploads a new slip──> under_review
```

- **Issuing a bill** (owner): pick an occupied room, then enter the item (rent, water, electricity, common fee or anything else), the amount and the due date (`YYYY-MM-DD`). The bill is saved in `bills` with the tenant's `uid`, so only that tenant sees it.
- **Paying** (tenant): the Bills tab lists every bill with its status and shows the outstanding balance (everything `pending` or `overdue`). The tenant picks a bill, chooses the slip photo from the gallery and sends it. The app scales the photo down and compresses it to a JPEG under 450 KB, stores it as Base64 inside the `payments` document (so no Firebase Storage bucket is needed), and moves the bill to `under_review` in the same batch. It refuses a second slip while one is still waiting.
- **Checking** (owner): for each room the owner sees the slips waiting for review with the image, and either approves (payment `approved`, bill `paid`) or rejects with a reason (payment `rejected`, bill `rejected`). Before changing anything it re-reads the payment and the bill to make sure nobody else changed them in the meantime.

### Repair requests

- The tenant picks a category (plumbing, electrical, furniture, other), writes a title and description and sends it. Requests go to `maintenanceRequests` with the tenant's `uid` and `roomId`. The list updates live, and a request can still be edited.
- The owner sees every request with a summary of how many are pending, in progress and completed, and changes the status: `pending` (รอดำเนินการ), `in_progress` (กำลังซ่อม), `completed` (ซ่อมเสร็จแล้ว). The tenant sees the new status right away.

### Announcements

The owner writes an announcement (title and message) and it is saved to `announcements`. Everyone sees the list, newest first, and it updates live. Only owner/admin accounts get the publish form.

### Screens

**Tenant app** (`DashboardScreen`, bottom bar):

| Tab | What's there |
| --- | --- |
| Home | outstanding balance, number of unpaid bills, shortcuts to bills, repairs and announcements |
| Bills | all bills with status, pay with a slip |
| แจ้งซ่อม | send a repair request and follow its status |
| Profile | account details and log out |

**Owner/admin app** (`ManageRoomsScreen`, bottom bar):

| Tab | What's there |
| --- | --- |
| Home | totals: rooms, occupied, vacant, paid, waiting for approval, rejected, unpaid |
| ห้องพัก | add, edit and delete rooms, link or remove a tenant, add a bill, open payment checking for a room |
| ประกาศ | publish and read announcements |
| แจ้งซ่อม | all repair requests and their status |
| โปรไฟล์ | log out |

## Firestore data

| Collection | Document id | Fields |
| --- | --- | --- |
| `users` | Firebase Auth uid | `uid`, `username`, `name`, `email`, `roomId`, `role` |
| `usernames` | username (lowercase) | `uid`, `email`, `roomId` (used to log in with a username and to stop duplicates) |
| `rooms` | room number, e.g. `A-1206` | `roomId`, `roomNumber`, `tower`, `floor`, `monthlyRent`, `username`, `tenantUid`, `status` (`available` / `occupied`) |
| `bills` | auto id | `uid`, `roomId`, `title`, `amount`, `dueDate`, `status`, `createdAt` |
| `payments` | random UUID | `paymentId`, `uid`, `billId`, `roomId`, `amount`, `slipBase64`, `status`, `createdAt`, `reviewedAt`, `rejectionReason` |
| `maintenanceRequests` | auto id | `requestId`, `uid`, `roomId`, `category`, `title`, `description`, `status`, `createdAt`, `updatedAt` |
| `announcements` | auto id | `title`, `message`, `createdAt`, `createdBy` |

Steps that change more than one document (registering, linking a tenant, sending or reviewing a payment) use Firestore batches or transactions, so they either all happen or none do.

## Project structure

```
app/src/main/java/com/example/condomanagement/
  MainActivity.kt            starts Firebase, picks the screen from login state and role
  data/model/                Bill, Room, User
  data/repository/           Firebase code: AuthRepository, BillRepository, PaymentRepository, RoomRepository
  viewmodel/                 AuthViewModel, BillViewModel, RoomViewModel (StateFlow UI state)
  ui/auth/                   LoginScreen, RegisterScreen
  ui/DashboardScreen.kt      tenant app
  ui/PaymentScreen.kt        pay a bill with a slip
  ui/MaintenanceScreen.kt    tenant repair requests
  ui/AnnouncementScreen.kt   announcements (tenant side)
  ui/ManageRoomsScreen.kt    owner/admin app: overview, rooms, tenants, bills
  ui/PaymentVerificationScreen.kt  owner checks slips for a room
  ui/AnnouncementsScreen.kt  announcements (admin side, with publish form)
  ui/AdminMaintenanceScreen.kt     owner handles repair requests
  ui/theme/                  colors, typography
```

The data flow is the usual Compose setup: a screen reads a `StateFlow` from a ViewModel, the ViewModel calls a repository, and the repository talks to Firebase with coroutines (`await()`). Some of the newer screens (rooms, repairs, announcements, payment checking) call Firestore directly and use snapshot listeners so lists update live.

## Running it

You need Android Studio (a recent version that supports AGP 9.3) and a phone or emulator on Android 8.0 (API 26) or newer.

1. Open the project folder in Android Studio and let Gradle sync.
2. Firebase: the app reads `app/google-services.json`. To use your own Firebase project instead, create one in the Firebase console, add an Android app with package name `com.example.condomanagement`, download its `google-services.json` into `app/`, and turn on **Authentication → Email/Password** and **Cloud Firestore**.
3. Run the `app` configuration.
4. Register an account in the app. To make it the owner, open Firestore in the Firebase console, find that user in `users` and change `role` to `owner`. Log out and back in.
5. As the owner, add a room and link a second (tenant) account to it, then add a bill. Log in as the tenant to pay it.

Firestore security rules aren't part of this repository; they're set in the Firebase console. For real use they should at least make sure a tenant can only read and write their own bills, payments and repair requests, and that only owner/admin accounts can write rooms, bills and announcements.

## Tech

- Kotlin 2.2, Jetpack Compose with Material 3, Material icons
- AndroidX ViewModel + StateFlow, Kotlin coroutines
- Firebase Authentication, Cloud Firestore (Firebase BoM 34)
- Coil for images
- minSdk 26, targetSdk 36
