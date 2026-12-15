# HabiTrage — Complete User Manual

**HabiTrage** is a 100% offline-first daily routine, habit, diet, workout, and to-do tracker. All data is stored locally on your device (`localStorage` under `habitrage_offline_v2`) with no account, server, or internet connection required.

---

## 1. Navigation Overview

### Top Bar
- **Menu (`≡`, top-left):** Opens the page switcher dropdown with four sections:
  - **Calendar** — Habit & routine views
  - **Diet Plan** — Food nutrition database and meal planner
  - **Gym** — Companion link to OpenGym (`https://opengym.ch/`)
  - **Todo List** — Task manager with priorities, due dates, and filters
- **HABITRAGE Logo (center):** Tapping the sunburst logo returns you to **Calendar → Year** overview from anywhere in the app.
- **Themes Icon (palette, top-right):** Opens the **Themes** page to switch or upload custom background themes.
- **Notification Bell (top-right):** Opens a quick **Schedule Reminder** summary showing how many routine blocks remain for the currently selected date, with a shortcut to **Open Day Schedule**.

### Bottom Navigation Bar
- **Home:** Jumps straight to the **Weekly Routine** dashboard (`Calendar → Week`).
- **Routines:** Opens the **Routines Library** to create and apply reusable routine templates.
- **Calendar:** Opens the main calendar workspace (`Year`, `Month`, `Week`, `Day`).
- **Insights:** Opens **HABITRAGE INSIGHTS** for completion statistics and tracked hours.
- **Profile:** Opens **Offline Data & Backup** for JSON export/import and demo data reset.

---

## 2. Calendar & Habit Tracking

When **Calendar** or **Home** is active, a segmented bar at the top lets you switch between four views:

1. **Year:** 12-month overview showing daily activity intensity across the year. Tap any month or day to drill down.
2. **Month:** Full monthly calendar grid with color-coded completion indicators for each day. Tap any date to select it.
3. **Week:** 7-day weekly routine dashboard showing scheduled habits per weekday and quick completion toggles.
4. **Day:** Detailed daily timeline grouped by time of day (**Morning**, **Afternoon**, **Evening**), plus a quick-add hour builder.

### Adding & Managing Habits (`+ New` Button)
- Tap the green **`+ New`** floating action button (visible in Calendar/Home views) to open the **New Habit** sheet.
- **Fields & Options:**
  - **Habit / Routine Name:** Enter the activity title.
  - **Start Time & Duration (Hours):** Sets the schedule block and automatically assigns **Morning** (`< 12:00`), **Afternoon** (`12:00–17:00`), or **Evening** (`≥ 17:00`).
  - **Icon / Mark:** Choose a category icon (Hydration, Study & Reading, Workout & Run, Mindfulness, Nutrition, Strength, Sleep, etc.) or a text mark.
  - **Status:** Mark an existing habit as **In Progress**, **Completed**, or **Missed**, or delete it.
  - **Save & Add Another:** Quickly add multiple habits without reopening the modal.

---

## 3. Routines Library (`Routines` Tab)

Use **Routines** to build reusable multi-habit templates (for example, a weekday morning routine or weekend reset) instead of adding habits one by one:
1. Tap **Create Routine** (or edit an existing template).
2. Enter a **Routine Name** and add individual habits (title, start time, duration, icon) using **+ Add Habit to Routine**.
3. Save the routine, then apply it to a specific day or week from the library.

---

## 4. Diet Plan (`Menu → Diet Plan`)

The **Diet Plan** page includes three sub-tabs at the top:

1. **Overview:** Searchable built-in offline food and nutrition database. Search by food name, vitamin, or mineral (e.g., *Almonds*, *Vitamin C*, *Iron*) and filter by category to inspect nutritional values.
2. **Diet Plan:** Browse and add foods into structured meal slots to build your plan.
3. **Your Diet:** View your saved daily diet routine, adjust or remove items, and track total nutritional intake.

---

## 5. Todo List (`Menu → Todo List`)

A standalone task manager for one-off or scheduled tasks:

- **Adding a Task:** Tap **`+ Add Task`**, enter a **Task Title** (required), optional **Description**, **Due Date**, **Due Time**, and **Priority** (`None`, `Low`, `Medium`, `High`), then tap **Add Task**.
  - *Note:* Adding a new task automatically switches the filter to **All** and clears any active search so the new task appears immediately.
- **Completing Tasks:** Tap the square checkbox on the left of any task card to toggle completion.
- **Editing & Deleting:** Tap a task's title/body to edit its details or mark it complete. Tap the trash icon on the right (or **Delete** inside the edit modal) to remove it.
- **Undo Deletion:** Deleting a task shows a 5-second **Undo** snackbar at the bottom so you can restore it with one tap.
- **Search, Sort & Filter:**
  - **Search Tasks:** Filter live by title or description.
  - **Sort By:** `Due Date`, `Created Date`, or `Priority`.
  - **Filter Pills:** `All`, `Pending`, `Completed`, or `Today` (tasks due on the current date). Overdue incomplete tasks are highlighted with an `Overdue` badge.

---

## 6. Gym (`Menu → Gym`)

Provides a quick companion card linking directly to **OpenGym** (`https://opengym.ch/`).
- In a browser, it opens in a new tab.
- In the Android APK, tapping the link opens `https://opengym.ch/` in your device's default browser.

---

## 7. Themes (`Themes` Icon in Top Bar)

Customize the app's background appearance:
- **Default Theme:** **Kraft Paper** (wheat-straw parchment aesthetic).
- **Custom Image Themes:**
  1. Tap the upload button to pick an image from your device (works in both desktop browsers and the Android APK file picker).
  2. Crop/adjust the image using the built-in canvas cropper and give the theme a name.
  3. Tap any saved theme card to activate it immediately, or tap **`✕`** on a custom card to delete it.

---

## 8. Insights (`Insights` Tab)

Displays **HABITRAGE INSIGHTS** calculated from your logged routine history:
- Total completed, in-progress, and missed habit blocks.
- Completion rate and total tracked hours across periods.

---

## 9. Profile & Offline Data Backup (`Profile` Tab)

Because HabiTrage stores all data locally on your device, use **Profile** to back up or transfer your data:

- **Export Backup (.json):** Saves a complete snapshot (`habitrage-backup-YYYY-MM-DD.json`) containing all habits, routines, diet entries, todo tasks, and custom themes.
  - On **Android APK**, this opens your phone's native file saver so you can choose where to save the `.json` file.
  - On **Desktop/Browser**, it downloads the `.json` file directly.
- **Import Backup (.json):** Opens a file picker to restore data from a previously exported `.json` backup. Importing replaces the current state and refreshes all views immediately.
- **Restore Sample Demo Data:** Resets the app to sample demo data (useful for testing; export a backup first if you want to keep your existing data).
