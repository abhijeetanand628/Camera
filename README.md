# Camera App

A feature-rich React Native camera application built with Expo, featuring photo/video capture, barcode scanning, and Firebase authentication.

## Features

- 📸 **Photo & Video Capture**: Take high-quality photos and record videos with your device camera
- 🔄 **Camera Controls**: Switch between front and back cameras, adjust zoom levels
- 📱 **Barcode Scanner**: Scan QR codes and various barcode types (EAN13, EAN8, PDF417, Aztec, DataMatrix)
- 🖼️ **Media Gallery**: View all captured photos and videos in a grid layout
- 🎥 **Video Playback**: Play recorded videos with full-screen support
- 🗑️ **Media Management**: Delete individual items or select multiple items for bulk deletion
- 🔐 **Firebase Authentication**: Secure login and signup functionality
- 💾 **Local Storage**: All captured media is saved locally using AsyncStorage

## Tech Stack

- **Framework**: React Native with Expo
- **Navigation**: Expo Router
- **Authentication**: Firebase Auth
- **Storage**: AsyncStorage
- **Camera**: expo-camera
- **Video**: expo-video
- **ML Kit**: @react-native-ml-kit (face detection, text recognition)
- **Language**: TypeScript

## Prerequisites

Before you begin, ensure you have the following installed:

- Node.js (v14 or higher)
- npm or yarn
- Expo CLI (`npm install -g expo-cli`)
- iOS Simulator (for iOS development) or Android Studio (for Android development)
- A Firebase project (for authentication)

## Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd Camera
```

2. Install dependencies:
```bash
npm install
```

3. Configure Firebase:
   - Create a Firebase project at [Firebase Console](https://console.firebase.google.com/)
   - Copy your Firebase configuration
   - Update `firebaseConfig.js` with your Firebase credentials:
   ```javascript
   const firebaseConfig = {
     apiKey: "YOUR_API_KEY",
     authDomain: "YOUR_AUTH_DOMAIN",
     projectId: "YOUR_PROJECT_ID",
     storageBucket: "YOUR_STORAGE_BUCKET",
     messagingSenderId: "YOUR_MESSAGING_SENDER_ID",
     appId: "YOUR_APP_ID",
     measurementId: "YOUR_MEASUREMENT_ID"
   };
   ```

4. Start the development server:
```bash
npm start
```

## Available Scripts

- `npm start` - Start the Expo development server
- `npm run android` - Run the app on Android device/emulator
- `npm run ios` - Run the app on iOS simulator
- `npm run web` - Run the app in web browser

## Project Structure

```
Camera/
├── app/
│   ├── (tabs)/
│   │   ├── index.tsx          # Main camera screen
│   │   ├── Detail.tsx          # Photo/video gallery
│   │   └── _layout.tsx         # Tab navigation layout
│   ├── auth/
│   │   ├── login.tsx           # Login screen
│   │   └── signup.tsx          # Signup screen
│   └── _layout.tsx             # Root layout
├── assets/                     # App icons and images
├── firebaseConfig.js           # Firebase configuration
├── AuthService.js              # Authentication service
├── app.json                    # Expo app configuration
├── package.json                # Dependencies
└── tsconfig.json              # TypeScript configuration
```

## Usage

### Authentication

1. **Sign Up**: Create a new account with email and password
2. **Login**: Sign in with your existing credentials
3. **Logout**: Use the logout button on the camera screen

### Camera Features

1. **Taking Photos**:
   - Tap "Take Photo" button to capture a photo
   - Photos are automatically saved to the gallery

2. **Recording Videos**:
   - Tap "Start Recording" to begin video recording
   - Tap "Stop Recording" to finish and save the video

3. **Camera Controls**:
   - **Flip**: Switch between front and back cameras
   - **Zoom**: Use the slider to adjust zoom level (0x to 1x)
   - **Barcode Mode**: Toggle barcode scanning mode

4. **Barcode Scanning**:
   - Enable "Barcode Mode"
   - Point the camera at a QR code or barcode
   - The detected code will be displayed in a modal

### Gallery Features

1. **Viewing Media**:
   - Navigate to the "Detail" tab to see all captured photos and videos
   - Tap any item to view it in full screen

2. **Deleting Media**:
   - **Single Item**: Open the item in full screen and tap "Delete"
   - **Multiple Items**: 
     - Tap "Select" to enter selection mode
     - Tap items to select them (or use "Select All")
     - Tap "Delete Selected" to remove all selected items

3. **Video Playback**:
   - Videos are marked with a play icon (▶) in the gallery
   - Tap a video to play it in full screen with playback controls

## Permissions

The app requires the following permissions:

- **Camera Permission**: Required for taking photos and recording videos
- **Microphone Permission**: Required for recording videos with audio

These permissions are requested automatically when you first use the camera features.

## Development

### Key Dependencies

- `expo-camera`: Camera functionality
- `expo-video`: Video playback
- `firebase`: Authentication
- `@react-native-async-storage/async-storage`: Local data storage
- `expo-router`: File-based routing
- `@react-native-ml-kit/face-detection`: Face detection capabilities
- `@react-native-ml-kit/text-recognition`: Text recognition capabilities

## Notes

- All captured media is stored locally on the device using AsyncStorage
- The app uses Firebase Authentication for user management
- Camera features require physical device or emulator with camera support
- Barcode scanning works best in well-lit environments

## License

This project is private.

## Version

1.0.0

