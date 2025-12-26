# Firebase Setup Guide for Laza E-commerce

## Overview
This guide walks through setting up Firebase Authentication and Firestore for the Laza app.

## Step 1: Create Firebase Project

1. Go to [Firebase Console](https://console.firebase.google.com)
2. Click "Create a new project"
3. Enter project name: `laza-ecommerce`
4. Accept terms and click "Create project"
5. Wait for project initialization (1-2 minutes)

## Step 2: Set Up Firebase Authentication

### Enable Email/Password Auth

1. In Firebase Console, go to **Authentication**
2. Click **Get Started**
3. Click **Email/Password**
4. Toggle **Enable** to turn it on
5. Click **Save**

### (Optional) Enable Password Reset Email

1. Go to **Authentication** → **Templates**
2. Click **Password reset email**
3. Customize if needed, click **Save**

## Step 3: Create Firestore Database

### Initialize Firestore

1. Go to **Firestore Database**
2. Click **Create database**
3. Choose region: `us-central1` (or nearest to you)
4. Start in **production mode** (we'll update rules)
5. Click **Enable**

### Create Collections

Firestore will auto-create collections when data is added. However, you can pre-create them:

#### Collection: `users`
- Document ID: `{uid}` (user's Firebase UID)
- Fields:
  - `email` (string)
  - `createdAt` (timestamp)

#### Collection: `carts`
- Document ID: `{uid}` (user's Firebase UID)
- Subcollection: `items`
  - Document ID: `{productId}`
  - Fields:
    - `productId` (string)
    - `quantity` (number)
    - `price` (number)
    - `addedAt` (timestamp)

#### Collection: `favorites`
- Document ID: `{uid}` (user's Firebase UID)
- Subcollection: `items`
  - Document ID: `{productId}`
  - Fields:
    - `productId` (string)
    - `title` (string)
    - `price` (number)
    - `image` (string)
    - `addedAt` (timestamp)

## Step 4: Deploy Firestore Rules

### Update Security Rules

1. Go to **Firestore Database** → **Rules**
2. Replace all content with:
rules_version = '2';
service cloud.firestore {
match /databases/{database}/documents {
// Users can only read/write their own data
match /users/{uid} {
allow read, write: if request.auth.uid == uid;
}
// Users can only access their own cart
match /carts/{uid}/items/{document=**} {
  allow read, write: if request.auth.uid == uid;
}

// Users can only access their own favorites
match /favorites/{uid}/items/{document=**} {
  allow read, write: if request.auth.uid == uid;
}
}
}

3. Click **Publish**

## Step 5: Get Firebase Config Files

### For Android

1. Go to **Project Settings** (gear icon)
2. Click **Your apps** → **Android**
3. If no Android app, click **Add app** and follow steps
4. Download `google-services.json`
5. Place it in: `android/app/google-services.json`

### For iOS

1. Go to **Project Settings** → **Your apps** → **iOS**
2. If no iOS app, click **Add app** and follow steps
3. Download `GoogleService-Info.plist`
4. Open Xcode, drag into project, and place in: `ios/Runner/GoogleService-Info.plist`
5. Ensure it's added to the "Runner" target

## Step 6: Update Flutter App Configuration

### pubspec.yaml

Ensure these dependencies are added:
```yaml
dependencies:
  firebase_core: ^latest
  firebase_auth: ^latest
  cloud_firestore: ^latest
  http: ^latest
  provider: ^latest
  intl: ^latest
```

### Initialize Firebase in main.dart
```dart
import 'package:firebase_core/firebase_core.dart';
import 'firebase_options.dart';

void main() async {
  WidgetsFlutterBinding.ensureInitialized();
  
  await Firebase.initializeApp(
    options: DefaultFirebaseOptions.currentPlatform,
  );
  
  runApp(MyApp());
}
```

## Step 7: Test Configuration

### Test Auth
```bash
flutter run
# Navigate to login screen
# Try signup with: test@example.com / TestPass123!
# Check Firebase Console Auth tab
```

### Test Firestore
```bash
# After login, add item to cart
# Check Firebase Console Firestore tab
# Verify data structure matches schema
```

## Step 8: Environment Variables (Optional)

Create `.env` file for Firebase config (do NOT commit sensitive keys):
FIREBASE_API_KEY=your_api_key
FIREBASE_PROJECT_ID=laza-ecommerce
FIREBASE_MESSAGING_SENDER_ID=your_sender_id
FIREBASE_APP_ID=your_app_id

Note: Firebase config files (`google-services.json`, `GoogleService-Info.plist`) are recommended to be in `.gitignore` for security.

## Troubleshooting

| Issue | Solution |
|-------|----------|
| Firebase not initializing | Ensure config files are in correct paths |
| "Unable to parse google-services.json" | Verify file is valid JSON; re-download from Firebase |
| Firestore permission denied | Check security rules and user UID in rules |
| Auth email not working | Enable email auth in Authentication settings |
| Quota exceeded | Check Firebase quota limits; may need to upgrade plan |

## Production Checklist

- [ ] Firebase project is created
- [ ] Authentication (email/password) is enabled
- [ ] Firestore database is created
- [ ] Collections are set up (users, carts, favorites)
- [ ] Security rules are deployed
- [ ] Config files are downloaded and placed correctly
- [ ] .gitignore includes sensitive files
- [ ] All Firebase dependencies are in pubspec.yaml
- [ ] App initializes Firebase on startup
- [ ] Test user account is created
