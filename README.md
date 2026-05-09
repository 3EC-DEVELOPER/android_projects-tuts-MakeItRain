# MakeItRain — Buttons, Logging & Formatting

> **Course project** — built while following [The Comprehensive Android App Development Masterclass](https://www.udemy.com/course/android-development-java-android-studio-masterclass/) by [Paulo Dichone](https://www.udemy.com/user/paulodichone/) on Udemy.
>
> This project is not original work. It was created for learning purposes only. Full credit to Paulo Dichone for the course content and instruction.

---

## About

A fun tap-to-earn style app where pressing a button adds £1,000 to a running total, displayed in local currency format. As the total increases, the text colour changes at set milestones. A second button demonstrates showing a `Toast` message. The project introduces event handling, number formatting, and dynamic UI updates.

## Concepts Covered

- Button click handling via XML `onClick` attribute and `View` parameter
- `TextView` updates based on user interaction
- `NumberFormat.getCurrencyInstance()` for locale-aware currency display
- Conditional colour changes with `setTextColor()` and `Color` constants
- `Toast` messages for brief on-screen feedback
- `Log.d()` for debug logging in Logcat
- Commenting out and refactoring code (comparing `OnClickListener` vs XML `onClick`)

## Tech

- Language: Java
- Min SDK: Android 5.0+
