# COVID-19 Vaccination Registration System (DSA Mini-Project)

A C++ console-based application built using a **custom Priority Queue (Linked List)** to manage COVID-19 vaccine registrations, priority-based slot allotment, and administrative controls.

---

## Features
- **Citizen Registration:** Validates unique Citizen ID, sex (`m/f`), age eligibility, comorbidities (`y/n`), and password confirmation.
- **Priority Queue-List:** Automatically inserts citizens in order of priority:
  1. Citizens already allocated a slot cannot be overridden (`+10000`).
  2. Citizens with comorbidities receive higher priority (`+1000`).
  3. Older citizens receive higher priority (`+ age`).
  4. Demoted citizens (who missed their previous slot) are moved to the rear with reduced priority.
- **User Login & Verification:** Password-protected login (3 attempts) to view personal details and allotted slot date, and confirm vaccination completion with admin authorization.
- **Admin Dashboard:**
  - Execute the daily slot allotment process (`run_process`) using `<ctime>` and `dateutil.h`.
  - Display top `n` entries in the queue or citizens scheduled for today.
  - Update daily available vaccine shots.
  - Change minimum age eligibility (automatically removes ineligible unallocated users).

---

## Project Structure
- `UserInterface.cpp` — Main menu, user/admin login, registration, and CLI flow.
- `citizen.h` — `Citizen` node class and `CitizenQueueList` priority queue-list implementation.
- `admin.h` — `Admin` class handling slot allotment, demotion, display, and eligibility updates.
- `dateutil.h` — Date formatting and next-day calculation helpers (including leap year handling).
- `Output.txt` — Sample console execution output.

---

## How to Compile and Run

```bash
g++ UserInterface.cpp -o vaccination_system
./vaccination_system
```

**Default Admin Password:** `vaccine`

> **Note:** `admin.h` uses `<ctime>` to read the system date and prevents running allotment twice on the same day. To test multi-day allotment in a single session, uncomment the manual `day/month/year` input block inside `Admin::run_process()` in `admin.h`.
