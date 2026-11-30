# Hospital Management System (v1)

**The first version of my Flutter and Firebase hospital app: patient registration, login, a profile and appointment booking.**

![Flutter](https://img.shields.io/badge/Flutter-Dart-02569B?logo=flutter&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-Auth_·_Firestore-FFCA28?logo=firebase&logoColor=black)

> This version has been superseded by **[HMSV3](https://github.com/iBlackFoxprod/HMSV3)**, which adds role-based portals for staff and administrators, Riverpod state management and a feature-first architecture.

---

## Features

- Splash screen, registration and login with Firebase Authentication
- Home screen and user profile
- Appointment booking stored in Cloud Firestore
- Shared custom widgets and an auth utility layer
- State management with Provider

## Tech stack

Flutter · Dart · Firebase Auth · Cloud Firestore · Realtime Database · Provider

## Getting started

```bash
git clone https://github.com/iBlackFoxprod/hospital-management-system.git
cd hospital-management-system
flutter pub get
flutter run
```

## Project structure

```text
lib/
  screens/   # splash, login, register, home, appointments, profile
  models/    # user model
  utils/     # auth helpers
  widgets/   # shared UI components
```

## Author

**Ali Bouzid**, Software Engineer · [LinkedIn](https://www.linkedin.com/in/alibouzid/) · [Portfolio](https://alibouzid.is-a.dev)
