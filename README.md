# Your Scan

Handwritten text recognition and conversion using OCR.

## Table of contents

- [Overview](#overview)
- [Features](#features)
- [How it works](#how-it-works)
- [Tech stack](#tech-stack)
- [Getting started](#getting-started)
- [Project structure](#project-structure)
- [Team](#team)

## Overview

Your Scan is a mobile app that turns handwritten notes into clean, editable digital text. It was built as a final year project for the B.Sc. Computer Science programme at Adeleke University, Ede.

Retyping handwritten notes is slow and error-prone. With Your Scan, you take or upload a picture of the writing, then read, edit and save it as text.

## Features

- Take a photo with the camera or pick one from your files
- Turn the writing in the photo into text
- Edit the text in a rich text editor
- Export it as a `.txt`, `.docx` or `.pdf` file and share it
- Search, sort, rename and delete saved files
- Sign up with email and password, and sync saved files to the cloud

Files are saved on the device, so an account is only needed for syncing.

## How it works

```mermaid
flowchart LR
    subgraph capture [1. Capture]
        A([Take or pick a photo])
    end
    subgraph read [2. Read]
        direction TB
        B[Upload to Cloudinary] --> C[APILayer reads the writing]
    end
    subgraph keep [3. Edit and keep]
        direction TB
        D[Edit the text] --> E([Export as txt, docx or pdf])
        D --> F[Save on the phone]
        F -->|when signed in| G([Sync to Firestore])
    end
    capture --> read --> keep

    classDef default fill:transparent,stroke:#888888
    style capture fill:transparent,stroke:#888888,stroke-dasharray:4
    style read fill:transparent,stroke:#888888,stroke-dasharray:4
    style keep fill:transparent,stroke:#888888,stroke-dasharray:4
```

Recognition depends on how clear the handwriting and the photo are.

## Tech stack

| Area | Tool |
| --- | --- |
| App | [React Native](https://reactnative.dev/docs/getting-started) with Expo SDK 52, in TypeScript |
| Camera | [expo-camera](https://docs.expo.dev/versions/latest/sdk/camera/) |
| Image hosting | [Cloudinary](https://cloudinary.com/documentation/upload_images) |
| Text recognition | [APILayer Image to Text](https://marketplace.apilayer.com/image_to_text-api) |
| Editor | [10tap editor](https://10play.github.io/10tap-editor/) |
| Accounts and sync | [Firebase Authentication](https://firebase.google.com/docs/auth) and [Firestore](https://firebase.google.com/docs/firestore) |
| Device storage | react-native-mmkv-storage |
| Design | Figma |

## Getting started

The app uses native code, so it needs a [development build](https://docs.expo.dev/develop/development-builds/introduction/). It does not run in Expo Go.

### 1. Requirements

- [Node.js](https://nodejs.org/en/download) and [Git](https://git-scm.com/downloads)
- For Android: [Android Studio](https://docs.expo.dev/workflow/android-studio-emulator/) with an emulator or a phone
- For iOS: a Mac with [Xcode](https://docs.expo.dev/workflow/ios-simulator/)
- A Cloudinary account with an unsigned upload preset
- An APILayer key for Image to Text

### 2. Clone and install

```bash
git clone https://github.com/sim-codes/your-scan.git
cd your-scan
npm install
```

### 3. Add your keys

Create a file named `.env.local` in the `your-scan` folder.

macOS and Linux:

```bash
touch .env.local
```

Windows PowerShell:

```powershell
New-Item .env.local
```

Open it in a text editor and add:

```
EXPO_PUBLIC_API_LAYER_API_KEY=your-apilayer-key
EXPO_PUBLIC_CLOUDINARY_CLOUD_NAME=your-cloud-name
EXPO_PUBLIC_CLOUDINARY_UPLOAD_PRESET=your-upload-preset
```

Git ignores `.env.local`. Values that start with `EXPO_PUBLIC_` are built into the app, so anyone with the app can read them.

### 4. Set up Firebase

The Firebase settings are in [FirebaseConfig.ts](FirebaseConfig.ts). To use your own project, replace them, then turn on email and password sign-in and create a Firestore database.

### 5. Run the app

Android:

```bash
npx expo run:android
```

iOS (macOS only):

```bash
npx expo run:ios
```

Once the development build is installed, `npm start` is enough for later runs.

## Project structure

```
your-scan/
├── App.tsx              Navigation and app entry
├── FirebaseConfig.ts    Firebase settings
├── assets/              Fonts and images
├── components/          Buttons, headers, forms and the image picker
├── lib/                 Text recognition, storage, sync, export and sign-in
├── screens/
│   ├── auth/            Log in and register
│   └── main/            Home, camera, upload, editor and profile
└── types/               TypeScript types
```

## Team

| Role | Name |
| --- | --- |
| Product design (UX/UI) | Oluwadimu Samuel |
| Development | Ibrahim Michael Oluwasegun |
