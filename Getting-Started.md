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
---

# Getting Started - Backend (Django DRF) ⚙️

This guide will help you set up the **Django REST Framework (DRF) backend** for the AI-Powered Tomato Disease Detection App.

## 📌 Prerequisites
Ensure you have the following installed:
- [Python 3.8+](https://www.python.org/downloads/)
- [pip](https://pip.pypa.io/en/stable/installation/)
- [Virtualenv](https://virtualenv.pypa.io/en/latest/)
- [PostgreSQL (optional)](https://www.postgresql.org/)
- [Git](https://git-scm.com/downloads) (for cloning the repository)

---

## 🔧 Installation Steps

### 1️⃣ **Clone the Repository**
```bash
git clone https://github.com/Macharia-Maurice/agro-scan-backend.git
cd agro-scan-backend
```

### 2️⃣ **Create a Virtual Environment**
```bash
python -m venv env
source env/bin/activate  # On Windows, use: env\Scripts\activate
```
### 3️⃣ **Install Dependencies**
```bash
pip install -r requirements.txt
```
### 4️⃣ **Apply Migrations**
```bash
python manage.py migrate
```
### 5️⃣ **Run the Server**
```bash
python manage.py runserver
```
The backend will be accessible at:
```bash
http://127.0.0.1:8000/
```

## 📡 API Endpoints

| Method  | Endpoint          | Description                         |
|---------|------------------|--------------------------------------|
| `POST`  | `/api/analyze/`   | Upload an image for AI diagnosis    |
| `GET`   | `/api/diseases/`  | Fetch list of known diseases        |


