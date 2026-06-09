# 🌍 Lingua (Dualingo) - Gamified Language Learning

Lingua (formerly Dualingo) is a comprehensive, gamified language learning application inspired by Duolingo. It is built as a universal app using React Native and Expo, featuring real-time messaging, live video calling, AI-powered integrations, and a beautiful native UI.

## ✨ Features

- **Gamified Learning Experience**: Interactive lessons, quizzes, and animations.
- **Real-Time Chat**: Integrated messaging functionality powered by Stream Chat.
- **Live Video Calls**: High-quality video and audio communication using Stream Video SDK.
- **AI Integrations**: OpenAI-powered features for intelligent language practice.
- **Secure Authentication**: Seamless user onboarding, login, and session management via Clerk.
- **Cross-Platform**: Runs universally on iOS, Android, and the Web.
- **Modern UI**: Styled efficiently using NativeWind v5 (Tailwind CSS v4) with fluid animations using Reanimated.
- **Analytics**: Deep user insights and tracking via PostHog.

## 🛠️ Tech Stack

### Core
- **Framework:** [Expo](https://expo.dev/) (SDK 56) & [React Native](https://reactnative.dev/)
- **Routing:** [Expo Router](https://docs.expo.dev/router/introduction/) (File-based routing)
- **Language:** [TypeScript](https://www.typescriptlang.org/)
- **Styling:** [NativeWind v5](https://www.nativewind.dev/) (Tailwind CSS v4)
- **State Management:** [Zustand](https://github.com/pmndrs/zustand)
- **Animations:** [React Native Reanimated](https://docs.swmansion.com/react-native-reanimated/) & Confetti/Haptics

### Backend & Integrations
- **Authentication:** [Clerk](https://clerk.com/) (`@clerk/expo`, `@clerk/backend`)
- **Chat & Video:** [Stream](https://getstream.io/) (`stream-chat-expo`, `@stream-io/video-react-native-sdk`)
- **AI:** [OpenAI SDK](https://openai.com/)
- **Analytics:** [PostHog](https://posthog.com/)

## 🚀 How to Run It Locally

Follow these steps to get the project up and running on your local machine.

### 1. Prerequisites
Make sure you have [Node.js](https://nodejs.org/) and `npm` (or `yarn`/`pnpm`) installed.
If testing on a physical device, download the **Expo Go** app on your iOS or Android device.

### 2. Clone the Repository
```bash
git clone https://github.com/Younes-sef/Lingua.git
cd Lingua
```

### 3. Install Dependencies
```bash
npm install
```

### 4. Setup Environment Variables
Create a `.env` file in the root of the project and populate it with your API keys. You will need keys for Clerk, Stream, PostHog, and OpenAI:

```env
# Clerk
EXPO_PUBLIC_CLERK_PUBLISHABLE_KEY=your_clerk_publishable_key
CLERK_SECRET_KEY=your_clerk_secret_key

# PostHog Analytics
EXPO_PUBLIC_POSTHOG_KEY=your_posthog_key
EXPO_PUBLIC_POSTHOG_HOST=https://us.i.posthog.com

# Stream (Chat & Video)
STREAM_API_KEY=your_stream_api_key
STREAM_API_SECRET=your_stream_secret_key

# OpenAI
OPENAI_API_KEY=your_openai_api_key
```

### 5. Start the Development Server
```bash
npx expo start
```

### 6. Open the App
- Press `a` in the terminal to open the app in an Android Emulator.
- Press `i` to open the app in an iOS Simulator.
- Scan the QR code with your camera (iOS) or the Expo Go app (Android) to run it on your physical device.

---

