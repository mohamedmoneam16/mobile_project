# Laza E-commerce Mobile App

A modern, feature-rich e-commerce mobile application built with Flutter, Firebase, and the Platzi Fake Store API.

## 📱 Features

- ✅ **User Authentication**: Email/password signup, login, password reset
- ✅ **Product Catalog**: Browse products from Platzi API with search functionality
- ✅ **Product Details**: View detailed information about products
- ✅ **Shopping Cart**: Add/remove items, update quantities, calculate totals
- ✅ **Favorites**: Save favorite products for later
- ✅ **Mock Checkout**: Complete order flow with success confirmation
- ✅ **User Profile**: View account info and logout
- ✅ **Data Persistence**: Firestore integration for cart and favorites
- ✅ **Loading States**: User-friendly loading indicators
- ✅ **Error Handling**: Comprehensive error dialogs and empty states

## 🛠️ Tech Stack

| Component | Technology |
|-----------|------------|
| Frontend | Flutter 3.x |
| State Management | Provider |
| Backend | Firebase (Auth + Firestore) |
| API | Platzi Fake Store API |
| Testing | Appium + WebdriverIO |
| Database | Cloud Firestore |

## 📋 Prerequisites

- Flutter SDK (v3.0 or higher)
- Dart SDK (v3.0 or higher)
- Android SDK / Xcode
- Node.js v16+ (for testing)
- Firebase Account
- Git

## 🚀 Getting Started

### 1. Clone Repository
```bash
git clone https://github.com/yourusername/laza-ecommerce.git
cd laza-ecommerce
```

### 2. Install Flutter Dependencies
```bash
flutter pub get
```

### 3. Set Up Firebase

Follow the detailed guide: [Firebase Setup Guide](docs/firebase_setup.md)

Key steps:
- Create Firebase project
- Enable Firebase Authentication (email/password)
- Create Firestore database
- Download config files:
  - `google-services.json` → `android/app/`
  - `GoogleService-Info.plist` → `ios/Runner/`
- Deploy security rules from `firestore.rules`

### 4. Run the App
```bash
# Android
flutter run -d android

# iOS
flutter run -d ios

# List available devices
flutter devices
```

## 📦 Project Structure
laza-ecommerce/
├── lib/                    # Main app code
│   ├── main.dart
│   ├── models/             # Data models
│   ├── screens/            # App screens
│   ├── providers/          # State management
│   ├── services/           # API & database services
│   └── widgets/            # Reusable widgets
├── appium_tests/           # E2E test scripts
├── docs/                   # Documentation
├── assets/                 # Images, fonts
├── test/                   # Unit & widget tests
└── builds/                 # Build artifacts
Detailed structure: [Architecture Guide](docs/architecture.md)

## 🔐 Firebase Configuration

### Security Rules

Firestore rules enforce:
- Users can only access their own data
- Cart and favorites are isolated per user
- All other access is denied

Deploy rules:
```bash
firebase deploy --only firestore:rules
```

### Collections Schema

**users**: User profile data
users/{uid}/
├── email (string)
└── createdAt (timestamp)

**carts**: Shopping cart items
carts/{uid}/items/{productId}/
├── productId (string)
├── quantity (number)
├── price (number)
└── addedAt (timestamp)

**favorites**: Saved products
favorites/{uid}/items/{productId}/
├── productId (string)
├── title (string)
├── price (number)
├── image (string)
└── addedAt (timestamp)

## 📡 API Integration

### Platzi Fake Store API

Endpoints used:
- `GET /products` - Fetch all products
- `GET /products/{id}` - Fetch product details

Base URL: `https://api.platzi.com/v1`

Rate limits: 100 requests/minute per IP

## 🧪 Testing

### Run Unit Tests
```bash
flutter test
```

### Run Widget Tests
```bash
flutter test test/widget/
```

### Run Appium Tests

Detailed guide: [Appium Setup](appium_tests/test_cases.md)

#### Quick Start
```bash
# Terminal 1: Start Appium
appium

# Terminal 2: Build and run tests
cd appium_tests
npm install
npm run test:auth
npm run test:cart
```

#### Test Cases

1. **Auth Test** (`AUTH-001`): Signup → Login → Navigate to Home
2. **Cart Test** (`CART-001`): Browse → Add to Cart → View Cart

## 🏗️ Building for Production

### Android APK
```bash
flutter build apk --release
# Output: build/app/outputs/flutter-app/app-release.apk
```

### Android App Bundle
```bash
flutter build appbundle --release
# Output: build/app/outputs/bundle/release/app-release.aab
```

### iOS IPA
```bash
flutter build ios --release
# Output: build/ios/iphoneos/Runner.app
```

For App Store distribution, use Xcode or fastlane.

## 📸 Screenshots

| Screen | Preview |
|--------|---------|
| Login | ![login](screenshots/auth/login_screen.png) |
| Signup | ![signup](screenshots/auth/signup_screen.png) |
| Home | ![home](screenshots/home/home_screen.png) |
| Product Detail | ![detail](screenshots/product/product_detail.png) |
| Cart | ![cart](screenshots/cart/cart_screen.png) |
| Checkout | ![checkout](screenshots/cart/checkout_screen.png) |
| Favorites | ![favorites](screenshots/favorites/favorites_screen.png) |
| Profile | ![profile](screenshots/profile/profile_screen.png) |

## 📹 Demo Video

Full app walkthrough: [video/app_demo.mp4](video/app_demo.mp4)

## 📚 Documentation

- [Architecture Guide](docs/architecture.md)
- [API Documentation](docs/api_documentation.md)
- [Firebase Setup](docs/firebase_setup.md)
- [Appium Testing](appium_tests/test_cases.md)
- [Test Results](docs/results/test_summary.md)
