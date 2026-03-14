# Lloyd's Pizza - Website with CMS Admin Panel

A simple, modern website for Lloyd's Pizza with an easy-to-use admin panel for managing content without coding.

## Features

✅ **Beautiful Website** - Responsive design that works on mobile and desktop
✅ **Simple Admin Panel** - Edit website content with a clean interface
✅ **Secure Login** - Username and password authentication
✅ **Free Hosting** - Deploy on Vercel (frontend), Railway (backend), Supabase (database)
✅ **No Code Required** - Client can manage content without technical knowledge

## Project Structure

```
lloyds-pizza-cms/
├── frontend/          # React website
│   ├── src/
│   │   ├── pages/     # Home, AdminLogin, AdminDashboard
│   │   ├── components/
│   │   └── styles/
│   └── package.json
├── backend/           # Express API server
│   ├── server.js
│   └── package.json
└── package.json       # Root package.json
```

## Local Development

### Prerequisites
- Node.js (v16 or higher)
- npm or yarn

### Setup

1. **Install dependencies**
```bash
npm install
cd frontend && npm install
cd ../backend && npm install
cd ..
```

2. **Create `.env` file in backend directory**
```bash
cp backend/.env.example backend/.env
```

3. **Set up Supabase** (see deployment guide)

4. **Run development servers**
```bash
npm run dev
```

This starts:
- Frontend: http://localhost:5173
- Backend: http://localhost:3000

## Admin Panel Access

- **URL**: `/admin/login`
- **Default Username**: `admin`
- **Default Password**: `admin123` (change this in production!)

## Deployment

See `DEPLOYMENT_GUIDE.md` for complete step-by-step instructions for:
- Deploying frontend to Vercel
- Deploying backend to Railway
- Setting up Supabase database
- Creating client login credentials

## Technologies Used

- **Frontend**: React, React Router, Axios, Vite
- **Backend**: Express.js, Node.js
- **Database**: Supabase (PostgreSQL)
- **Authentication**: JWT
- **Hosting**: Vercel, Railway, Supabase

## Support

For issues or questions, contact your administrator.
