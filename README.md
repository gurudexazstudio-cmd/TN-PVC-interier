# TN-PVC Interiors Mobile App

A futuristic, professional mobile application for TN-PVC Interiors service and utility platform. Built with React Native, Expo, and TypeScript.

## Features

### ✅ Authentication System
- Welcome screen with branding
- Login page (email/phone + password)
- Signup page (registration form)
- Compulsory authentication - users must log in before accessing the app
- Auto-redirect to Login if not authenticated

### ✅ 11 Complete Screens
1. **Welcome Screen** - App introduction and branding
2. **Login Page** - User authentication
3. **Signup Page** - Account creation
4. **Home Page** - Dashboard with onboarding carousel
5. **Map Page** - Service locations with live availability pins
6. **Shopping Page** - Product listing, categories, cart system
7. **Contact & Availability Page** - Live availability, call/WhatsApp options
8. **Alert Page** - Service alerts, order alerts, notifications
9. **Profile Page** - User info, edit profile, logout
10. **App Settings Page** - Appearance toggle (light/dark theme)
11. **Search Page** - Global search (products, service areas, info)

### ✅ Futuristic UI Components
- **Futuristic Header** - Search, notifications, settings icons
  - Auto-hide on scroll down, show on scroll up
  - Glassmorphism/futuristic styling
  - Dynamic scroll-based animations
- **Smart Bottom Navigation** - 5 main pages
  - Smooth animations
  - Glowing selection indicator
  - Adaptive icons for light/dark theme

### ✅ Theme System
- Full light + dark theme support
- Professional, minimalistic design
- Consistent typography, spacing, icons
- Soft shadows, modern transitions
- Theme persistence with AsyncStorage

### ✅ Additional Features
- Real account system (no fake/AI users)
- Clean modern layout
- Smooth transitions and animations
- Optimized navigation
- Fully responsive for all device sizes

## Tech Stack

- **Framework**: React Native with Expo
- **Language**: TypeScript
- **Navigation**: React Navigation
- **State Management**: Zustand
- **Storage**: AsyncStorage
- **Maps**: React Native Maps
- **Location**: Expo Location
- **UI**: Expo Vector Icons, Expo Blur, Expo Linear Gradient
- **Animations**: React Native Reanimated

## Installation

1. **Prerequisites**
   ```bash
   npm install -g expo-cli
   ```

2. **Install Dependencies**
   ```bash
   cd tn-pvc-interiors
   npm install
   ```

3. **Start the App**
   ```bash
   npm start
   ```

4. **Run on Device**
   - Scan the QR code with Expo Go app (iOS/Android)
   - Or press `i` for iOS simulator / `a` for Android emulator

## Project Structure

```
tn-pvc-interiors/
├── src/
│   ├── components/          # Reusable UI components
│   │   ├── FuturisticHeader.tsx
│   │   └── SmartBottomNav.tsx
│   ├── navigation/          # Navigation configuration
│   │   ├── RootNavigator.tsx
│   │   ├── AuthNavigator.tsx
│   │   ├── MainTabNavigator.tsx
│   │   └── types.ts
│   ├── screens/            # All app screens
│   │   ├── auth/           # Authentication screens
│   │   └── main/           # Main app screens
│   ├── store/              # State management (Zustand)
│   │   ├── authStore.ts
│   │   ├── themeStore.ts
│   │   ├── cartStore.ts
│   │   └── notificationStore.ts
│   └── theme/              # Theme configuration
│       ├── colors.ts
│       └── theme.ts
├── App.tsx                 # Main app entry point
├── package.json
└── README.md
```

## Configuration

### Environment Variables
Create a `.env` file in the root directory (optional):
```env
# Add any environment variables here
```

### Firebase Setup (Optional)
For production, integrate Firebase Authentication:
1. Create a Firebase project
2. Add your Firebase config to the app
3. Update authentication logic in `src/store/authStore.ts`

## Usage

### Authentication Flow
1. Launch app → Welcome screen
2. Click "Get Started" → Login screen
3. Or click "Create Account" → Signup screen
4. After login → Home screen (main app)

### Theme Toggle
- Go to Settings
- Toggle "Dark Mode" switch
- Theme preference is saved automatically

### Navigation
- Use bottom navigation bar for main pages
- Use header icons for Search, Notifications, Settings
- All screens support smooth transitions

## Development

### Code Style
- TypeScript for type safety
- Functional components with hooks
- Styled with StyleSheet (no external styling libraries for components)
- Consistent naming conventions

### Adding New Features
1. Create screen in `src/screens/`
2. Add route in navigation
3. Update store if needed
4. Follow existing patterns

## Build & Deploy

### Android
```bash
expo build:android
```

### iOS
```bash
expo build:ios
```

### EAS Build (Recommended)
```bash
npm install -g eas-cli
eas build --platform android
eas build --platform ios
```

## License

Private - TN-PVC Interiors

## Support

For issues or questions, contact the development team.

