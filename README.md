# HabitPlate 🍽️💪

**Smart meal planning powered by fitness routines and real-life schedules**

HabitPlate is a **serverless, mobile-first application** that generates **intelligent meal schedules** by combining:

* Nutritionist-defined meal plans (with structured meal templates)
* Trainer-defined gym routines (including exercises with sets and reps)
* The user’s real schedule via **Google Calendar sync**

The goal is to help users **eat the right meals at the right time**, aligned with their workouts and daily commitments.

---

## 🚀 What HabitPlate Does

HabitPlate helps users:

* Follow a **nutrition plan** that already includes real meal examples
* Automatically adapt meals based on **workout focus and exercise demand**
* Schedule meals around **Google Calendar events**
* Receive **next-meal reminders** so they’re prepared
* View a **weekly meal plan** and a **daily timeline**

HabitPlate does **not** invent meals. It intelligently selects and adjusts meals from nutritionist-approved templates.

---

## 🧠 Key Features

### Nutritionist-driven meal planning

* Nutritionist defines:

  * Meal slots (e.g. Breakfast, Lunch, Dinner)
  * At least **3 templates per slot**
* Templates include:

  * Structured ingredients (name, quantity, unit, category)
  * Tags (e.g. `high_carb`, `quick_prep`)
  * Allowed swap groups for safe substitutions

### Workout-aware intelligence

* Trainer defines:

  * Workout days and focus
  * Exact exercises with sets and rep ranges
* HabitPlate:

  * Analyzes workout demand
  * Selects meal templates that best support performance and recovery

### Schedule-aware timing

* Google Calendar sync (MVP)
* Meals are scheduled:

  * Within the user’s eating window
  * Around meetings, classes, or work blocks
* If time is tight, quicker-prep templates are preferred

### Notifications

* “Next meal” reminders
* MVP uses local notifications
* Designed to support Firebase Cloud Messaging (FCM)

---

## 🏗️ Architecture Overview

HabitPlate is a **serverless application** built with modern, scalable tools.

### Frontend

* **Flutter**
* **Dart**
* Mobile-first UI (iOS / Android)

### Backend

* **Firebase Cloud Functions**
* **TypeScript**
* Event-driven logic (no always-on server)

### Database

* **Firebase Firestore**

### Authentication

* **Firebase Authentication**

---

## 🗂️ Repositories

HabitPlate is intentionally split into **two repositories**:

### 1️⃣ `habitplate-backend`

**Firebase backend (TypeScript)**

Contains:

* Firestore schema logic
* Recommendation engine
* Google Calendar sync
* Meal scheduling logic
* Notification triggers

Tech:

* Firebase Cloud Functions
* TypeScript
* Firestore
* Google Calendar API

---

### 2️⃣ `habitplate-mobile`

**Flutter mobile application**

Contains:

* Onboarding UI (nutrition plan, routine, calendar)
* Dashboard (today’s meals + next meal)
* Weekly meal plan view
* Firebase integration

Tech:

* Flutter
* Dart
* Firebase SDKs

---

## 🔄 How the System Works

1. User logs in (Firebase Auth)
2. User enters:

   * Nutrition plan (slots + templates)
   * Gym routine (days + exercises)
   * Connects Google Calendar
3. Data is stored in Firestore
4. Backend function generates weekly meal plan
5. Meal events are written to Firestore
6. Flutter app updates automatically
7. User receives reminders for upcoming meals

---

## 📈 Scalability

* Firestore scales automatically
* Cloud Functions scale per request
* No server maintenance required
* Designed to support many users and frequent updates

---

## 🛠️ Maintainability

* Clear separation between frontend and backend
* Modular backend services (calendar, planner, scheduler)
* Strong typing with TypeScript and Dart
* Designed for future feature expansion

---

## 🎯 Project Status

🚧 **In active development**

Current focus:

* Backend foundation
* Google Calendar sync (MVP)
* Flutter onboarding and dashboard screens

---

## 📚 Learning Goals

* Full-stack mobile development
* Serverless backend architecture
* Scheduling and calendar integration
* Real-world recommendation logic

---

## 🧾 Disclaimer

HabitPlate provides general meal planning assistance and is not medical or nutritional advice.

---

## ✨ Author

**HabitPlate**
Built as a learning-focused full-stack project using Flutter, Firebase, and TypeScript.
