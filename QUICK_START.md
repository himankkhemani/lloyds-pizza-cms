# Quick Start Guide

## For Developers

### 1. Clone the project
```bash
git clone https://github.com/YOUR_USERNAME/lloyds-pizza-cms.git
cd lloyds-pizza-cms
```

### 2. Install dependencies
```bash
npm install
cd frontend && npm install
cd ../backend && npm install
cd ..
```

### 3. Set up environment variables

Create `backend/.env`:
```
PORT=3000
NODE_ENV=development
SUPABASE_URL=your_supabase_url
SUPABASE_KEY=your_supabase_key
ADMIN_USERNAME=admin
ADMIN_PASSWORD_HASH=$2a$10$YIjlrBxYzqjJeqKJlJqK.eYzYzYzYzYzYzYzYzYzYzYzYzYzYzYzYz
JWT_SECRET=your-secret-key
```

### 4. Run locally
```bash
npm run dev
```

- Frontend: http://localhost:5173
- Backend: http://localhost:3000

### 5. Test admin panel
- Go to http://localhost:5173/admin/login
- Username: `admin`
- Password: `admin123`

## Customization

### Change website colors
Edit `frontend/src/styles/Home.css` and `frontend/src/styles/AdminDashboard.css`

### Add more content fields
1. Update the database table in Supabase
2. Update `backend/server.js` to handle new fields
3. Update `frontend/src/pages/AdminDashboard.jsx` to show new fields

### Change admin credentials
1. Generate a bcrypt hash at https://bcrypt.online
2. Update `ADMIN_PASSWORD_HASH` in `backend/.env`

## Deployment

See `DEPLOYMENT_GUIDE.md` for complete instructions.

## File Structure

```
frontend/
├── src/
│   ├── pages/
│   │   ├── Home.jsx          # Homepage
│   │   ├── AdminLogin.jsx    # Login page
│   │   └── AdminDashboard.jsx # Admin panel
│   ├── components/
│   │   └── ProtectedRoute.jsx # Auth protection
│   ├── styles/
│   │   ├── Home.css
│   │   ├── AdminLogin.css
│   │   └── AdminDashboard.css
│   ├── App.jsx               # Main app
│   └── main.jsx              # Entry point
├── index.html
├── vite.config.js
└── package.json

backend/
├── server.js                 # Express server
├── .env                      # Environment variables
└── package.json
```

## Common Tasks

### Add a new page
1. Create `frontend/src/pages/NewPage.jsx`
2. Add route in `frontend/src/App.jsx`
3. Add link in navigation

### Add a new admin field
1. Add column to Supabase table
2. Add field to `backend/server.js` (GET and POST endpoints)
3. Add input to `frontend/src/pages/AdminDashboard.jsx`

### Change the homepage content
Edit `frontend/src/pages/Home.jsx` and `frontend/src/styles/Home.css`

### Add images
1. Upload to a CDN (e.g., Cloudinary)
2. Use the URL in your code
3. Don't store images locally

## Troubleshooting

### "Cannot find module" error
```bash
npm install
cd frontend && npm install
cd ../backend && npm install
```

### Port already in use
Change the port in `backend/server.js` or `frontend/vite.config.js`

### CORS errors
Make sure `backend/server.js` has `cors()` enabled

### Database connection errors
Check your Supabase credentials in `.env`

## Need Help?

- Check the error message carefully
- Look at browser console (F12)
- Check server logs
- Review the DEPLOYMENT_GUIDE.md

Happy coding! 🚀
