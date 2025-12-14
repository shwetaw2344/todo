# Taskify - Quest Management System

A gamified task management application built with React, Firebase, and Tailwind CSS. Complete daily quests, earn XP, and level up through a rank system.

## Features

- **User Authentication**: Firebase anonymous and custom token authentication
- **Quest Management**: Create, edit, and complete daily quests
- **Gamification System**: 
  - 6-level rank system (E → S)
  - Streak tracking with XP progression
  - Level-up rewards and rank-down penalties
  - Inactivity tracking (36+ hours)
- **Quest History**: Archive and view completed quests by date
- **Duration Tracking**: 
  - Predefined durations (7 days, 21 days, 1 month)
  - Custom date ranges
- **Responsive Design**: Works on mobile and desktop with adaptive UI
- **Dark Mode**: Cyberpunk-inspired UI with blue neon theme

## Tech Stack

- **Frontend**: React 18
- **Database**: Firebase Firestore
- **Authentication**: Firebase Auth
- **Styling**: Tailwind CSS
- **Icons**: Lucide React
- **Build Tool**: Vite
- **UI Components**: Custom React components with Tailwind

## Project Structure

```
todo/
├── src/
│   ├── App.jsx          # Main application component
│   ├── main.jsx         # React DOM entry point
│   └── index.css        # Global styles
├── index.html           # HTML entry point
├── package.json         # Dependencies and scripts
├── vite.config.js       # Vite configuration
├── tailwind.config.js   # Tailwind CSS configuration
├── postcss.config.js    # PostCSS configuration
└── .gitignore          # Git ignore rules
```

## Installation

1. Clone the repository
```bash
git clone <repository-url>
cd todo
```

2. Install dependencies
```bash
npm install
```

3. Set up Firebase configuration
   - Create a `src/firebase.config.js` file with your Firebase credentials
   - Update the `__firebase_config` and `__app_id` global variables in `App.jsx`

4. Start the development server
```bash
npm run dev
```

5. Build for production
```bash
npm run build
```

## Configuration

### Firebase Setup

Update the Firebase configuration in `src/App.jsx`:

```javascript
const firebaseConfig = {
  apiKey: "YOUR_API_KEY",
  authDomain: "YOUR_AUTH_DOMAIN",
  projectId: "YOUR_PROJECT_ID",
  storageBucket: "YOUR_STORAGE_BUCKET",
  messagingSenderId: "YOUR_MESSAGING_SENDER_ID",
  appId: "YOUR_APP_ID"
};
```

## Features Explained

### Rank System
- **Levels**: E, D, C, B, A, S
- **XP Requirements**: 100% per level
- **Duration Impact**: Total XP gain depends on chosen duration
- **Rank Down**: If streak drops below 0, you lose a rank
- **Reset**: Annual reset to Level E if inactive for 12 months

### Completion Logic
- All daily quests must be completed to unlock rewards
- XP is distributed based on the duration period (7/21/30 days or custom)
- Only one reward per day
- Completed quests are archived to history

### Inactivity Penalty
- 36+ hours without logging in: -25 streak points
- If streak goes negative: lose 1 rank and reset to 75% XP

## Usage

1. **Welcome Screen**: Enter your username to start
2. **Setup Screen**: Configure quest duration and add initial quests
3. **Dashboard**: Manage your daily quests
4. **Quest Completion**: Mark all quests complete to earn rewards
5. **History**: View your completed quests over time

## Keyboard Shortcuts

- **Enter**: Submit text input in quest fields

## Browser Support

- Chrome/Chromium 90+
- Firefox 88+
- Safari 14+
- Edge 90+

## License

This project is created with AI assistance and is provided as-is.

## Notes

- Firebase database structure uses: `/artifacts/{appId}/users/{uid}/`
- Each user has: `profile`, `quests`, and `history` collections
- Local state and Firebase are synced automatically
- Mobile menu provides access to options on smaller screens

## Future Enhancements

- [ ] Social features (compare streaks)
- [ ] Custom quest categories
- [ ] Achievement badges
- [ ] Quest templates
- [ ] Dark/Light theme toggle
- [ ] Export history as CSV
- [ ] Multiple quest sets per day
