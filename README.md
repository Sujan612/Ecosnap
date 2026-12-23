# EcoSnap

![Flutter](https://img.shields.io/badge/Flutter-02569B?logo=flutter&logoColor=white)
![TensorFlow Lite](https://img.shields.io/badge/TensorFlow%20Lite-FF6F00?logo=tensorflow&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?logo=firebase&logoColor=black)

A Flutter app that identifies plants and animals from a photo, using a TensorFlow Lite model that runs on the phone.

## Features

- **Snap or upload** a photo and see the top 3 matches with confidence scores
- **On-device recognition** across 34 classes; the model itself needs no internet
- **Honest results:** a warning appears when confidence is below 50%
- **Optional Pl@ntNet fallback** for plant photos the local model is unsure about
- **Species details** from Cloud Firestore, with photos from Unsplash
- **Home feed** with eco facts and recently viewed discoveries

## How recognition works

```mermaid
flowchart TD
    A[Camera or gallery] --> B[Resize to model input]
    B --> C[TensorFlow Lite model]
    C --> D{Top confidence under 50%<br/>and Pl@ntNet key set?}
    D -->|no| E[Show local top 3]
    D -->|yes| F[Ask Pl@ntNet]
    F --> G[Use it only if more confident]
```

## Supported classes

**Plants and crops:** aloe vera, banana, cassava, coconut, corn, cucumber, eggplant, ginger, guava, kale, long beans, mango, orange, paddy, papaya, chili pepper, pineapple, shallot, soybean, spinach, sweet potato, tobacco, water apple, watermelon

**Animals:** butterfly, cat, chicken, cow, dog, elephant, horse, sheep, spider, squirrel

## Tech stack

| Area | Used |
|---|---|
| App | Flutter, Dart |
| Machine learning | `tflite_flutter` |
| Data | Firebase, Cloud Firestore |
| APIs | Pl@ntNet, Unsplash |

## Getting started

Requirements: Flutter (Dart SDK 3.3+), an Android device or emulator, and a Firebase project.

1. Clone and install:
   ```bash
   git clone https://github.com/Sujan612/Ecosnap.git
   cd Ecosnap
   flutter pub get
   ```
2. In your Firebase project, register an Android app with the ID `com.example.untitled1` and replace `android/app/google-services.json` with yours.
3. Create these Firestore collections:

   | Collection | Holds |
   |---|---|
   | `data` | One document per species (ID such as `aloe-vera`), with fields such as `scientificName`, `family`, `category` |
   | `eco_facts` | `title` and `description` for the home carousel |
   | `recent_discoveries` | Written by the app |

4. Put your own Unsplash access key in `lib/Services/unsplash_service.dart`.
5. Run it. The Pl@ntNet key is optional:
   ```bash
   flutter run --dart-define=PLANTNET_API_KEY=your-key
   ```

## Project structure

```
lib/
  main.dart      App entry and Firebase setup
  Demo/          Screens: splash, home, recognition, results, details, profile
  Services/      Pl@ntNet and Unsplash clients
assets/models/   TensorFlow Lite models and class labels
```

## Status and roadmap

- [x] On-device recognition and species details
- [ ] Working profile screen (currently a placeholder)
- [ ] Automated tests
- [ ] iOS Firebase configuration
