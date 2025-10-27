# ⏰ Assignment 7 — Alarm Manager Activity Launcher

## 🧩 Overview
This Android app demonstrates how to use **AlarmManager** to schedule and launch an Activity at a specific time selected by the user.  
It allows users to set a time using a **TimePicker**, and when that time is reached, a new Activity automatically opens — even if the app is in the background.

---

## ⚙️ Features
- Lets the user **select a specific time** using a TimePicker.  
- Schedules an exact alarm using **AlarmManager**.  
- Displays a **Toast message** when the alarm triggers.  
- Automatically **opens another Activity (TargetActivity)** at the scheduled time.  
- Handles **Android 12+ exact alarm permission** gracefully.  
- Uses **BroadcastReceiver** to listen for and respond to the alarm event.

---

## 🧠 Key Concepts
- **AlarmManager** → Schedules tasks to run at exact times.  
- **PendingIntent** → Grants permission to external components (like AlarmManager) to execute code on your app’s behalf.  
- **BroadcastReceiver** → Responds when the alarm triggers.  
- **TimePicker** → Allows the user to pick the desired time.  
- **Intent Flags** → Ensures `TargetActivity` opens correctly from the background.  
- **Permissions Handling (Android 12+)** → Requests "Alarms & reminders" permission if not already granted.

---

## ▶️ App Flow
1. User selects a time using the **TimePicker**.  
2. When “Set Time to Open Activity” is clicked:  
   - The selected time is stored in a `Calendar` object.  
   - If that time has already passed today, it automatically schedules for tomorrow.  
3. The app checks if it can schedule exact alarms (for Android 12+).  
   - If not, it opens the system settings for the user to grant permission.  
4. When the system time matches the scheduled time, the **AlarmReceiver** triggers.  
5. The **BroadcastReceiver** displays a Toast and opens the **TargetActivity** automatically.

---

## 🧱 App Components
### 1. **MainActivity**
Handles:
- Time selection using `TimePicker`.
- Scheduling the alarm using `AlarmManager`.
- Handling alarm permission on Android 12 and above.

### 2. **AlarmReceiver**
- Listens for the scheduled alarm event.
- Shows a **Toast** when the time is reached.
- Launches the **TargetActivity** automatically.

### 3. **TargetActivity**
- Displays a confirmation message:
  > “🎉 Target Activity Opened Automatically!”

---

## 🧩 UI Layouts
### **activity_main.xml**
- Vertical layout with a **TimePicker** and a **Button** labeled “Set Time to Open Activity”.

### **activity_target.xml**
- Centered text message confirming the alarm successfully opened the new Activity.

---

## 🧰 Tech Stack
- **Language:** Kotlin  
- **Framework:** Android SDK  
- **Components Used:** AlarmManager, PendingIntent, BroadcastReceiver, TimePicker  
- **Minimum SDK:** 21+  
- **Target SDK:** Android 13+ (with alarm permission support)

---

## ⚙️ Permissions
For Android 12 (API 31) and above:
- The app must have **exact alarm permission** (`SCHEDULE_EXACT_ALARM`).
- The app will automatically open the **system settings** for the user to enable it if needed.

---

## 🧩 Output
- After selecting a time and pressing the button:  
  → A Toast confirms the time is set.  
  → When that time arrives, another Toast appears saying  
  **“Scheduled Time Reached!”**  
  → Then the **TargetActivity** automatically opens with the message:  
  **“🎉 Target Activity Opened Automatically!”**

---

## 🧹 Cleanup & Safety
- Handles permission gracefully to avoid crashes.  
- Ensures alarms are scheduled safely using `setExactAndAllowWhileIdle()`.  
- Works even if the device is idle or screen is off.

---

## 👨‍💻 Author
**ShobhU**  
*College Student | Exploring Android System Services | Focused on Building Smart Utility Apps*
