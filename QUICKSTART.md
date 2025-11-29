# Quick Start Guide - TN-PVC Interiors App

## Installation Steps

1. **Navigate to the project directory:**
   ```bash
   cd tn-pvc-interiors
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Start the development server:**
   ```bash
   npm start
   ```

4. **Run on your device:**
   - **iOS Simulator**: Press `i` in the terminal
   - **Android Emulator**: Press `a` in the terminal
   - **Physical Device**: 
     - Install "Expo Go" app from App Store/Play Store
     - Scan the QR code displayed in the terminal

## First Run Setup

1. The app will start with the **Welcome Screen**
2. Click **"Get Started"** to go to Login
3. For testing, you can:
   - **Login** with any email/password (mock authentication)
   - **Signup** to create a new account
4. After login, you'll see the **Home Screen** with onboarding carousel

## Testing Features

### Theme Toggle
- Go to **Settings** (via header icon or Profile → Settings)
- Toggle **Dark Mode** switch
- Theme preference is saved automatically

### Navigation
- Use **Bottom Navigation** for main pages (Home, Map, Shopping, Contact, Alerts)
- Use **Header Icons** for:
  - 🔍 **Search** - Global search functionality
  - 🔔 **Notifications** - View alerts (with badge count)
  - ⚙️ **Settings** - App settings

### Sample Data
- **Shopping**: Browse products in different categories
- **Map**: View service locations (mock data)
- **Contact**: See live availability and contact options
- **Alerts**: Notifications appear here (can be added programmatically)

## Project Structure Overview

```
tn-pvc-interiors/
├── src/
│   ├── components/       # Reusable UI components
│   ├── navigation/       # Navigation setup
│   ├── screens/         # All 11 screens
│   ├── store/           # State management
│   ├── theme/           # Theme configuration
│   └── utils/           # Helper functions
├── App.tsx              # Main entry point
└── package.json         # Dependencies
```

## Key Features Implemented

✅ **11 Complete Screens**
✅ **Compulsory Authentication** 
✅ **Futuristic Header** with scroll animations
✅ **Smart Bottom Navigation** with 5 tabs
✅ **Light & Dark Theme** with persistence
✅ **Smooth Animations** throughout
✅ **Real Account System** (no fake users)

## Troubleshooting

### Common Issues

1. **Module not found errors:**
   ```bash
   rm -rf node_modules
   npm install
   ```

2. **Metro bundler cache issues:**
   ```bash
   npm start -- --clear
   ```

3. **TypeScript errors:**
   ```bash
   npm run typecheck
   ```

## Next Steps

- Add real backend API integration
- Implement Firebase Authentication
- Add actual product/service data
- Integrate real map services
- Add push notifications
- Implement payment gateway (for shopping)

## Notes

- Current authentication is **mock-based** for development
- Replace mock data with real API calls
- Maps require API keys (Google Maps/Mapbox)
- Location permissions needed for Map screen

