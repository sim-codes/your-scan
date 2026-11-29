# Welcome to your-scan 👋

Your Scan

Handwritten text recognition and conversion using OCR.

Your Scan is a handwritten text recognition and conversion application that turns handwritten notes into clean, editable digital text. It was built as a final year project for the B.Sc. Computer Science program at Adeleke University, Ede.

Retyping handwritten notes is slow and error-prone. Your Scan lets users capture or upload an image of handwriting and converts it into digital text they can read, edit, and save.

Features
Capture or upload images of handwritten text
OCR-based recognition of handwriting
Conversion of recognized text into editable digital text

Tech Stack

Frontend / App: React Native
OCR / Recognition: APILayer OCR API
FireBase: Backend as a service to handle authentication data storage and document management
Design: Figma


Usage
Open the app.
Capture a photo or upload an image of handwritten text.
Wait for the app to process the image.
Review the recognized text, edit it if needed, and [copy / save / export] it.
How It Works
Image input: the user provides a photo or scan of handwriting.
Preprocessing: [e.g. resizing, grayscale, noise removal, if applicable].
Recognition: the OCR engine identifies the handwritten characters.
Conversion: the recognized output is returned as editable text.

Team
Role	Name
Product design (UX/UI)	Oluwadimu Samuel
Development	Segun Ibrahim Michael (SIM)
Limitations and Future Improvements
Recognition accuracy depends on handwriting clarity and image quality
[Add known limitations]
[Add planned improvements, e.g. more languages, better accuracy, cloud sync]

This is an [Expo](https://expo.dev) project created with [`create-expo-app`](https://www.npmjs.com/package/create-expo-app).

## Get started

1. Install dependencies

   ```bash
   npm install
   ```

2. Start the app

   ```bash
    npx expo start
   ```

In the output, you'll find options to open the app in a

- [development build](https://docs.expo.dev/develop/development-builds/introduction/)
- [Android emulator](https://docs.expo.dev/workflow/android-studio-emulator/)
- [iOS simulator](https://docs.expo.dev/workflow/ios-simulator/)
- [Expo Go](https://expo.dev/go), a limited sandbox for trying out app development with Expo

You can start developing by editing the files inside the **app** directory. This project uses [file-based routing](https://docs.expo.dev/router/introduction).

## Get a fresh project

When you're ready, run:

```bash
npm run reset-project
```

This command will move the starter code to the **app-example** directory and create a blank **app** directory where you can start developing.

## Learn more

To learn more about developing your project with Expo, look at the following resources:

- [Expo documentation](https://docs.expo.dev/): Learn fundamentals, or go into advanced topics with our [guides](https://docs.expo.dev/guides).
- [Learn Expo tutorial](https://docs.expo.dev/tutorial/introduction/): Follow a step-by-step tutorial where you'll create a project that runs on Android, iOS, and the web.

## Join the community

Join our community of developers creating universal apps.

- [Expo on GitHub](https://github.com/expo/expo): View our open source platform and contribute.
- [Discord community](https://chat.expo.dev): Chat with Expo users and ask questions.
