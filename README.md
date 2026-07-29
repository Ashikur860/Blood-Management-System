# LifeLink Blood Management System 🩸

LifeLink is a modern, production-ready, responsive Blood Management System built with React, Vite, TypeScript, Tailwind CSS, Supabase backend integration, Framer Motion, and Recharts.

## 📁 Saved Project Path
`C:\Users\Gadget360\.gemini\antigravity\scratch\lifelink-blood-management`

## 🚀 How to Run Locally

### Option 1: Double-click Batch Launcher
Double-click `start-lifelink.bat` inside the project folder.

### Option 2: Terminal Command
```bash
cd C:\Users\Gadget360\.gemini\antigravity\scratch\lifelink-blood-management
npm run dev
```
Open **http://localhost:5173/** in your browser.

## 🛠️ Project Structure
```
lifelink-blood-management/
├── src/
│   ├── assets/
│   ├── components/
│   │   ├── auth/           # Login, Register, Role Selector Modal
│   │   ├── common/         # Navbar, Sidebar, Footer, CommandPalette
│   │   ├── dashboards/     # Donor, Patient, Hospital, BloodBank, Admin Dashboards
│   │   ├── emergency/      # Live Emergency SOS Dispatch Page
│   │   ├── landing/        # Hero, Stats, Blood Groups Grid, Features, FAQs
│   │   ├── search/         # Advanced Search & Interactive Map View
│   │   └── ui/             # Digital Certificate Modal & Badges
│   ├── context/            # Auth, Theme, Language, and Data Contexts
│   ├── data/               # Mock dataset & English/Bangla translations
│   ├── lib/                # Supabase client & utility functions
│   ├── types/              # TypeScript domain types
│   ├── App.tsx             # Main routing and layout
│   ├── index.css           # Tailwind CSS styles
│   └── main.tsx            # Entry point
├── supabase_schema.sql     # 15 Tables PostgreSQL database schema
├── start-lifelink.bat      # Quick launcher script
├── tailwind.config.js      # Custom theme colors & animations
├── vite.config.ts          # Vite build configuration
└── package.json            # Dependencies
```

## 🛢️ Supabase Database Schema
The complete SQL file containing all 15 tables, Row Level Security (RLS) policies, triggers, and seed data is saved at:
- `supabase_schema.sql` (or `C:\Users\Gadget360\.gemini\antigravity\scratch\supabase_schema.sql`) 
