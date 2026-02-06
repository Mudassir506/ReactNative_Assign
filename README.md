# React Native Authentication Boilerplate

A comprehensive React Native boilerplate with authentication functionality including login, signup, and user management.

## Features

- ✅ Complete authentication flow (Login/Signup)
- ✅ Navigation with Auth and App stacks
- ✅ Context-based state management
- ✅ AsyncStorage for session persistence
- ✅ Reusable UI components
- ✅ TypeScript support
- ✅ Modern UI design
- ✅ Form validation
- ✅ Loading states
- ✅ Error handling

## Project Structure

```
src/
├── components/
│   └── common/
│       ├── CustomButton.tsx
│       └── CustomInput.tsx
├── context/
│   └── AuthContext.tsx
├── navigation/
│   └── AppNavigator.tsx
└── screens/
    ├── auth/
    │   ├── LoginScreen.tsx
    │   └── SignupScreen.tsx
    └── app/
        └── HomeScreen.tsx
```

## Getting Started

> **Note**: Make sure you have completed the [Set Up Your Environment](https://reactnative.dev/docs/set-up-your-environment) guide before proceeding.

### Step 1: Install Dependencies

```sh
npm install
```

### Step 2: iOS Setup (if running on iOS)

For iOS, install CocoaPods dependencies:

```sh
cd ios && pod install
```

### Step 3: Start Metro

First, you will need to run **Metro**, the JavaScript build tool for React Native.

```sh
npm start
```

### Step 4: Build and run your app

With Metro running, open a new terminal window/pane from the root of your React Native project, and use one of the following commands to build and run your Android or iOS app:

#### Android
```sh
npm run android
```

#### iOS
```sh
npm run ios
```

## Usage

### Login Credentials
For testing purposes, use these credentials:
- **Email**: test@example.com
- **Password**: password

### Authentication Flow

1. **Login Screen**: Users can sign in with email and password
2. **Signup Screen**: New users can create an account  
3. **Home Screen**: Authenticated users see their dashboard
4. **Session Persistence**: User sessions are stored locally

## Dependencies

### Core Dependencies
- `react-native` - Core React Native framework
- `react` - React library

### Navigation
- `@react-navigation/native` - Navigation library
- `@react-navigation/stack` - Stack navigator
- `react-native-screens` - Native screens optimization
- `react-native-safe-area-context` - Safe area handling
- `react-native-gesture-handler` - Gesture handling

### Storage & State
- `@react-native-async-storage/async-storage` - Local storage
- React Context API - State management

### UI Components
- `react-native-vector-icons` - Icon library

## Customization

### Styling
All styles are defined within each component using StyleSheet. You can easily modify colors, fonts, and layouts.

### Authentication Logic
The authentication logic is in `src/context/AuthContext.tsx`. Currently uses mock authentication, but can be easily connected to a backend API.

### Navigation
Navigation is configured in `src/navigation/AppNavigator.tsx`. Add new screens to the appropriate stack (AuthStack or AppStack).

## Development

### Adding New Screens
1. Create screen component in `src/screens/`
2. Add to navigator in `AppNavigator.tsx`
3. Update TypeScript types if needed

### Custom Components
Reusable components are in `src/components/common/`. Follow the existing patterns for consistency.

## Troubleshooting

If you're having issues getting the app to run, see the [React Native Troubleshooting](https://reactnative.dev/docs/troubleshooting) page.

## Learn More

To learn more about React Native, take a look at the following resources:

- [React Native Website](https://reactnative.dev) - learn more about React Native.
- [Getting Started](https://reactnative.dev/docs/environment-setup) - an **overview** of React Native and how setup your environment.
- [Learn the Basics](https://reactnative.dev/docs/getting-started) - a **guided tour** of the React Native **basics**.
- [Blog](https://reactnative.dev/blog) - read the latest official React Native **Blog** posts.
- [`@facebook/react-native`](https://github.com/facebook/react-native) - the Open Source; GitHub **repository** for React Native.
