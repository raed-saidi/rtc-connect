# RCT Connect - Running Club de Tunis

[![#MaraTechEsprit2026](https://img.shields.io/badge/%23MaraTechEsprit2026-FF6B35?style=for-the-badge)](https://github.com)
[![React](https://img.shields.io/badge/React-18.3-61DAFB?style=flat-square&logo=react)](https://reactjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.6-3178C6?style=flat-square&logo=typescript)](https://www.typescriptlang.org/)
[![Vite](https://img.shields.io/badge/Vite-5.4-646CFF?style=flat-square&logo=vite)](https://vitejs.dev/)
[![Capacitor](https://img.shields.io/badge/Capacitor-8.0-119EFF?style=flat-square&logo=capacitor)](https://capacitorjs.com/)

## About

**RCT Connect** is a mobile & web application built for the **Running Club de Tunis (RCT)** — a Tunisian sports community dedicated to running. It centralizes member communication, event management, performance tracking, and Strava integration.

Developed for **#MaraTechEsprit2026**.

## Team

| Name | GitHub |
|------|--------|
| Yosr Kharrat | [yosrk](https://github.com/yosrkharrat) |
| Raed Saidi | [raed-saidi](https://github.com/raed-saidi) |
| Aziz Bounhas | [BounhasAziz](https://github.com/BounhasAziz) |

## Tech Stack

### Frontend
- **React 18** + **TypeScript** + **Vite**
- **Tailwind CSS** + **shadcn/ui** (Radix UI primitives)
- **React Router** (HashRouter for mobile compatibility)
- **TanStack Query** for data fetching
- **Leaflet / React-Leaflet** for maps
- **Recharts** for statistics
- **Capacitor 8** for native iOS & Android builds

### Backend
- **Node.js** + **Express** + **TypeScript**
- **better-sqlite3** for the database
- **JWT** authentication with **bcrypt** password hashing
- **Zod** schema validation
- **Multer** for file uploads
- **Strava API** integration

## Prerequisites

- **Node.js** >= 18
- **npm**
- **Git**

## Getting Started

### 1. Clone & install

```bash
git clone https://github.com/<your-account>/rct-connect.git
cd rct-connect

# Frontend dependencies
npm install

# Backend dependencies
cd backend
npm install
cd ..
```

### 2. Configure environment

Create `backend/.env`:

```env
PORT=3001
JWT_SECRET=your_super_secret_jwt_key
STRAVA_CLIENT_ID=your_strava_client_id
STRAVA_CLIENT_SECRET=your_strava_client_secret
STRAVA_REDIRECT_URI=http://localhost:8080/strava/callback
```

Create `.env` in the root (frontend, optional):

```env
VITE_API_URL=http://localhost:3001/api
```

### 3. Seed the database

```bash
cd backend
npm run seed
cd ..
```

### 4. Run in development

```bash
cd backend
npm run dev

npm run dev
```

### Default admin account
- **Email:** `admin@rct.tn`
- **Password:** `123`

## Production Build

```bash
# Frontend
npm run build

# Backend
cd backend
npm run build
npm start
```

## Mobile (Capacitor)

```bash
# Android
npm run cap:android

# iOS
npm run cap:ios
```

## Features

- **Authentication** — JWT-based login/register with role management (Admin, Coach, Member, Visitor)
- **Stories** — Create, view, and interact with photo stories
- **Posts** — Share content with images, likes, and comments
- **Events** — Create running events with map routes, registration limits, and real-time chat
- **Strava Integration** — Sync distance, runs, and activity data
- **Messaging** — Real-time event chat
- **Notifications** — Push notifications and in-app notification center
- **Statistics** — Distance tracking, run count, pace, streaks, and leaderboards
- **Calorie Tracker** — Track calories burned per activity
- **Admin Panel** — User management, role assignment, group management, program sharing
- **Accessibility** — WCAG 2.1 AA: skip links, keyboard navigation, ARIA labels, high contrast mode, font size options
- **Dark/Light Mode** — Theme toggle with persistence
- **Multi-language** — i18n support
- **Mobile Native** — iOS and Android via Capacitor

## Project Structure

```
rct-connect/
├── src/                    # Frontend source
│   ├── components/         # Reusable React components
│   │   └── ui/             # shadcn/ui components
│   ├── pages/              # Route pages
│   │   └── admin/          # Admin pages
│   ├── contexts/           # React contexts (Auth, Theme, Language, Accessibility)
│   ├── hooks/              # Custom hooks
│   ├── lib/                # API client, utilities, store
│   ├── types/              # TypeScript type definitions
│   └── assets/             # Static assets (logo, images)
├── backend/                # Backend source
│   ├── src/
│   │   ├── routes/         # Express API routes
│   │   ├── middleware/     # Auth middleware
│   │   ├── scripts/        # Utility scripts
│   │   ├── types/          # Backend types
│   │   ├── db.ts           # SQLite database layer
│   │   ├── seed.ts         # Database seeder
│   │   └── index.ts        # Server entry point
│   └── data/               # Database files (gitignored)
├── public/                 # Static public files
│   └── posts-rct/          # RCT post images
├── android/                # Capacitor Android project
├── ios/                    # Capacitor iOS project
├── capacitor.config.ts     # Capacitor configuration
├── vite.config.ts          # Vite configuration
├── tailwind.config.ts      # Tailwind CSS configuration
├── tsconfig.json           # TypeScript configuration
└── package.json            # Frontend dependencies & scripts
```

## Scripts

| Script | Description |
|--------|-------------|
| `npm run dev` | Start frontend dev server |
| `npm run build` | Build frontend for production |
| `npm run lint` | Run ESLint |
| `npm run test` | Run unit tests |
| `npm run test:watch` | Run tests in watch mode |
| `npm run cap:android` | Build & open in Android Studio |
| `npm run cap:ios` | Build & open in Xcode |

## Testing

```bash
npm run test          # Run once
npm run test:watch    # Watch mode
```

## License

Developed for the **Running Club de Tunis** as part of **#MaraTechEsprit2026**.

## Contact

- Email: runningclubtunis@gmail.com
- Instagram: [@running_club_tunis](https://instagram.com/running_club_tunis)
- Facebook: [RC Tunis](https://www.facebook.com/rctunis/)
