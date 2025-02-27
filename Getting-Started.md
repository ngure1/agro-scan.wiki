# Getting Started - Frontend (Flutter) 🚀

This guide will help you set up the **Flutter frontend** of the AI-Powered Tomato Disease Detection App.

## 📌 Prerequisites
Ensure you have the following installed:
- [Flutter SDK](https://flutter.dev/docs/get-started/install)
- [Dart SDK](https://dart.dev/get-dart)
- [Android Studio](https://developer.android.com/studio) or [VS Code](https://code.visualstudio.com/) (with Flutter extension)
- Android Emulator or a physical device
- [Git](https://git-scm.com/downloads) (for cloning the repository)

---

## 🔧 Installation Steps

### 1️⃣ **Clone the Repository**
```bash
git clone https://github.com/your-username/your-frontend-repo.git
cd your-frontend-repo
```

### 2️⃣ **Install Dependencies**
```bash
flutter pub get
```
### 3️⃣ **Connect to Backend**
- Open the file
```bash
lib/core/constants.dart
```
- Update the baseUrl with your backend API URL:
```dart
class Urls{
  static String baseUrl = "http://your-backend-ip:8000";
}
```
### 4️⃣ **Run the App**
```bash
flutter run
```