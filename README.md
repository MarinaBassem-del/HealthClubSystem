# 🏋️ Health Club Management System

A full-featured **Java desktop application** for managing a health club, built for the **COM 210 – Advanced Programming** course. The project is split into two Maven modules: a core business logic library and a JavaFX GUI frontend.

---

## 📁 Project Structure

```
NetBeansProjects/
├── healthclubsystem/      # Core logic (console-based & data layer)
│   └── src/main/java/com/mycompany/healthclubsystem/
└── HealthClubGUI/         # JavaFX GUI frontend
    └── src/main/java/com/mycompany/healthclubgui/
```

---

## 🧩 OOP Concepts Demonstrated

| Concept | Where Applied |
|---|---|
| **Inheritance** | `Admin`, `Coach`, `Member` all extend `User` |
| **Encapsulation** | Private fields with getters/setters in all model classes |
| **Abstraction** | Abstract class `User` with abstract methods |
| **Polymorphism** | `toCSV()` and `generateReport()` overridden per class |
| **Interface** | `Reportable` interface implemented by all user types |
| **Aggregation** | `Member` has-a `Coach` (independent lifecycle) |
| **Association** | `Schedule` and `Message` reference `Coach` and `Member` |
| **Composition** | `Main` owns all data lists (destroyed with Main) |

---

## 📦 Module 1 — `healthclubsystem` (Core / Data Layer)

### Classes

| File | Description |
|---|---|
| `User.java` | Abstract base class for all users. Implements `Encapsulation` and `Abstraction`. Holds `id`, `name`, `username`, `password`, and `role`. |
| `Admin.java` | Extends `User`. Represents an admin with full system access. Overrides `toCSV()` and `generateReport()`. |
| `Coach.java` | Extends `User`. Represents a coach who can be assigned to members. |
| `Member.java` | Extends `User`. Holds `assignedCoachName`, `subscriptionEndDate`, and `phone`. Has the richest state among user types. |
| `Reportable.java` | Interface with a single `generateReport()` method. Implemented by all `User` subclasses. |
| `FileManager.java` | Handles all file I/O. Loads and saves users, bills, messages, schedules, and all other data to `.txt` files. Also links object relationships after loading (e.g. links members to coaches). |
| `Bill.java` | Represents a payment bill with amount, date, and member info. |
| `Attendance.java` | Tracks check-in/check-out records per member. |
| `Schedule.java` | Represents a training session scheduled between a coach and a member. |
| `Message.java` | In-app message sent between users (coach ↔ member, admin ↔ any). |
| `WorkoutPlan.java` | A workout plan assigned to a member, containing a list of exercises. |
| `WorkoutExercise.java` | A single exercise entry inside a `WorkoutPlan` (name, sets, reps, notes). |
| `BodyProgress.java` | Tracks a member's body measurements over time (weight, fat %, date). |
| `Salary.java` | Represents a salary record for a coach (amount, month, status). |
| `InventoryItem.java` | Represents a gym inventory item (name, quantity, price). |
| `Coupon.java` | Discount coupon with code, type (`PERCENTAGE` / `FIXED`), and value. |
| `DigitalContract.java` | Membership contract with status (`PENDING`, `SIGNED`, `CANCELLED`) and PDF generation support. |
| `FamilyPackage.java` | Represents a group membership for a family, linking multiple members to one package. |
| `FrozenMembership.java` | Tracks a membership freeze request (start/end date, reason). |
| `Referral.java` | Tracks a referral from one member to another, with status (`PENDING`, `REWARDED`). |
| `SplitPayment.java` | Represents an installment payment plan, with a list of `Installment` objects tracking paid/unpaid amounts. |
| `WhatsAppService.java` | Sends WhatsApp notifications via the Twilio API (used for billing alerts, expiry reminders, etc.). |
| `Main.java` | Entry point for the console version. Handles login, registration, and role-based menu navigation. |

---

## 🖥️ Module 2 — `HealthClubGUI` (JavaFX Frontend)

### Classes

| File | Description |
|---|---|
| `LoginScreen.java` | The application entry point (`Application`). Shows the animated login form and routes users to the correct screen based on their role. |
| `SplashScreen.java` | Animated splash/intro screen shown on startup before the login page appears. |
| `AdminScreen.java` | Full admin dashboard with tabs for managing members, coaches, bills, schedules, messages, inventory, reports, and more. |
| `CoachScreen.java` | Coach dashboard showing assigned members, schedules, messages, attendance, and workout plans. |
| `MemberScreen.java` | Member dashboard showing subscription info, personal schedule, messages, workout plans, and body progress. |
| `NewFeaturesAdminTab.java` | Extra admin tab handling advanced features: coupons, referrals, digital contracts, split payments, family packages, frozen memberships, and WhatsApp notifications. |
| `WorkoutPlanScreen.java` | Screen for creating and managing workout plans and exercises for a specific member. |
| `InventoryScreen.java` | Dedicated screen for managing gym equipment and supply inventory (add, edit, delete items). |
| `SalaryScreen.java` | Screen for managing and viewing coach salary records. |
| `ChartsPanel.java` | Renders data visualisation charts using JavaFX Canvas (no external library). Includes body progress chart, attendance chart, and revenue chart. |
| `AttendanceManager.java` | Manages check-in/check-out logic and displays attendance history in the GUI. |
| `ContractPdfGenerator.java` | Generates a PDF membership contract using Apache PDFBox and saves it to disk. |
| `TranslationService.java` | Live UI translation service supporting 8+ languages (English, Arabic, French, Spanish, and more) via HTTP API calls. |
| `ScreenTranslator.java` | Applies translations from `TranslationService` to all visible UI labels on a screen. |
| `AppState.java` | Holds shared global state (current user, data lists) passed between screens. |

---

## 🗂️ Data Files

The system persists data to plain-text CSV-style files in the project root:

| File | Contents |
|---|---|
| `users.txt` | All registered users (admin, coach, member) |
| `bills.txt` | Payment records |
| `messages.txt` | In-app messages |
| `schedules.txt` | Training sessions |
| `attendance.txt` | Check-in records |
| `workout_plans.txt` | Workout plans |
| `pins.txt` | PIN codes for members |
| `body_progress.txt` | Body measurement history |
| `contracts.txt` | Digital contracts |
| `coupons.txt` | Discount coupons |
| `referrals.txt` | Member referrals |
| `split_payments.txt` | Installment payment plans |
| `family_packages.txt` | Family membership packages |
| `frozen.txt` | Frozen membership records |
| `backup_*/` | Automatic daily backups of all data files |

---

## 🚀 How to Run

### Requirements
- Java 17+
- NetBeans IDE (or any Maven-compatible IDE)
- JavaFX SDK

### Steps
1. Open the project in NetBeans.
2. Build `healthclubsystem` first (it is a dependency of `HealthClubGUI`).
3. Run `HealthClubGUI` — the `LoginScreen` class is the JavaFX `Application` entry point.

### Default Credentials
Check `users.txt` for existing test accounts, or register a new account from the login screen.

---

## 🛠️ Technologies Used

- **Java 17** — core language
- **JavaFX** — GUI framework
- **Apache PDFBox** — PDF contract generation
- **Maven** — build & dependency management
- **Twilio API** — WhatsApp notifications
- **LibreTranslate / HTTP API** — live UI translation
- **File I/O** — plain-text persistent storage (no database)

---

## 👩‍💻 Author

**Marina Bassm**
> *"Code is just logic with a little obsession mixed in."* 💻✨

🎓 COM 210 – Advanced Programming | Project 10
🏋️ Built with caffeine, Java, and way too many late nights
