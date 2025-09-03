<<<<<<< HEAD
# news_weather_pro

A new Flutter project.

## Getting Started

This project is a starting point for a Flutter application.

A few resources to get you started if this is your first Flutter project:

- [Lab: Write your first Flutter app](https://docs.flutter.dev/get-started/codelab)
- [Cookbook: Useful Flutter samples](https://docs.flutter.dev/cookbook)

For help getting started with Flutter development, view the
[online documentation](https://docs.flutter.dev/), which offers tutorials,
samples, guidance on mobile development, and a full API reference.
=======
# 📱 Flutter News & Weather Pro  

A **Flutter-based mobile application** that combines **news headlines, weather forecasts, and user interaction features** into one app.  
Built with **clean architecture (MVVM + Repository Pattern)**, **offline-first caching**, and **token-based authentication**.  

---

## ✨ Features
- 🔐 **Authentication** (Login/Register, token storage, auto-login, logout)  
- 📰 **News Feed** (categories, pagination, caching with Hive, offline support)  
- 🌤 **Weather Forecast** (current + 7-day forecast, geolocation, offline cache)  
- ❤️ **User Interaction** (likes, comments, favorites/bookmarks)  
- ⚡ **Offline-first Architecture** (Hive + API sync, stale-while-revalidate strategy)  
- 🔔 **Notifications & Background Sync** (new headlines, favorite categories)  
- 🎨 **Polished UI/UX** (dark mode, error states, pull-to-refresh, search with debounce)  
- 🧪 **Testing Ready** (unit & widget tests)  

---

## 🏗 Tech Stack
- **Flutter** (Dart)  
- **State Management:** Provider  
- **Networking:** Dio  
- **Secure Storage:** flutter_secure_storage  
- **Local DB & Cache:** Hive  
- **Background Tasks:** Workmanager  
- **Notifications:** Firebase Local Notifications  

---

## 📂 Project Structure
```
lib/
├── core/          → errors, utils, constants
├── data/          → models, API services, repositories
├── ui/            → screens, widgets, state providers
├── main.dart      → entry point
```

---

## 🚀 Roadmap (Sprints)
- **Sprint 1**: Project setup + Authentication (ReqRes API)  
- **Sprint 2**: News feed (NewsAPI.org) + caching  
- **Sprint 3**: Weather module (Open-Meteo API)  
- **Sprint 4**: User interaction (likes, comments, bookmarks, preferences)  
- **Sprint 5**: Error handling, performance optimization  
- **Sprint 6**: Background sync + notifications  
- **Sprint 7**: Polishing, search, favorites, testing  

---

## 🛠 Setup & Installation
1. Clone repo:  
   ```bash
   git clone https://github.com/your-username/flutter-news-weather-pro.git
   ```

2. Install dependencies:

   ```bash
   flutter pub get
   ```
3. Run app:

   ```bash
   flutter run
   ```

---

## 📌 License

This project is for **learning & portfolio purposes**.
Feel free to fork & experiment. 🚀
>>>>>>> origin/main
