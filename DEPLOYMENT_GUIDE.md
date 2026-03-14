# Complete Deployment Guide - Lloyd's Pizza Website

**This guide is written for complete beginners. No technical knowledge required!**

---

## Table of Contents
1. [What You'll Need](#what-youll-need)
2. [Step 1: Set Up Supabase (Database)](#step-1-set-up-supabase-database)
3. [Step 2: Deploy Backend to Railway](#step-2-deploy-backend-to-railway)
4. [Step 3: Deploy Frontend to Vercel](#step-3-deploy-frontend-to-vercel)
5. [Step 4: Connect Everything](#step-4-connect-everything)
6. [Step 5: Create Client Login](#step-5-create-client-login)
7. [Testing Your Website](#testing-your-website)
8. [Troubleshooting](#troubleshooting)

---

## What You'll Need

Before starting, have these ready:

1. **A GitHub account** (free) - This is where your code lives
   - Go to https://github.com and sign up if you don't have an account

2. **A Supabase account** (free) - This is your database
   - Go to https://supabase.com and sign up

3. **A Railway account** (free) - This hosts your backend
   - Go to https://railway.app and sign up

4. **A Vercel account** (free) - This hosts your website
   - Go to https://vercel.com and sign up

5. **Your project files** - You have these already!

---

## Step 1: Set Up Supabase (Database)

### What is Supabase?
Supabase is where your website content is stored. When your client edits text on the admin panel, it gets saved here.

### Instructions

**1. Go to Supabase**
- Open https://supabase.com in your browser
- Click the green "Start your project" button
- Sign in with your GitHub account (easiest option)

**2. Create a new project**
- Click "New Project"
- Give it a name: `lloyds-pizza`
- Choose a password (write it down!)
- Choose a region closest to you
- Click "Create new project"
- Wait 2-3 minutes for it to set up

**3. Create the database table**
- On the left sidebar, click "SQL Editor"
- Click "New Query"
- Copy and paste this code:

```sql
CREATE TABLE website_content (
  id BIGSERIAL PRIMARY KEY,
  heroTitle TEXT,
  heroDescription TEXT,
  aboutText TEXT,
  address TEXT,
  phone TEXT,
  hours TEXT,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);
```

- Click the blue "Run" button
- You should see "Success. No rows returned" - that's good!

**4. Get your credentials**
- Click "Settings" (bottom left)
- Click "API"
- Copy the "Project URL" (looks like `https://xxxxx.supabase.co`)
- Copy the "anon public" key (long string of letters and numbers)
- Save these somewhere safe - you'll need them later!

---

## Step 2: Deploy Backend to Railway

### What is Railway?
Railway is a server that runs your admin panel login and content saving logic.

### Instructions

**1. Go to Railway**
- Open https://railway.app in your browser
- Click "Start Project"
- Click "Deploy from GitHub repo"
- If asked, connect your GitHub account

**2. Create a new project**
- Click "Create New Project"
- Click "GitHub Repo"
- Click "Configure GitHub App"
- Select your GitHub account
- Click "Install & Authorize"
- Go back to Railway

**3. Add your project to GitHub**
- Open your computer's terminal/command prompt
- Navigate to your project folder
- Run these commands:

```bash
git init
git add .
git commit -m "Initial commit"
git remote add origin https://github.com/YOUR_USERNAME/lloyds-pizza-cms.git
git branch -M main
git push -u origin main
```

Replace `YOUR_USERNAME` with your actual GitHub username.

**4. Deploy on Railway**
- Go back to https://railway.app
- Click "New Project"
- Click "Deploy from GitHub repo"
- Find and select `lloyds-pizza-cms`
- Click "Deploy"
- Wait for the deployment to finish (2-5 minutes)

**5. Add environment variables**
- On Railway, click your project
- Click "Variables"
- Add these variables:

| Key | Value |
|-----|-------|
| `PORT` | `3000` |
| `NODE_ENV` | `production` |
| `SUPABASE_URL` | (paste your Supabase URL from Step 1) |
| `SUPABASE_KEY` | (paste your Supabase key from Step 1) |
| `ADMIN_USERNAME` | `admin` |
| `ADMIN_PASSWORD_HASH` | `$2a$10$YIjlrBxYzqjJeqKJlJqK.eYzYzYzYzYzYzYzYzYzYzYzYzYzYzYzYz` |
| `JWT_SECRET` | `your-secret-key-12345` |

**6. Get your backend URL**
- Click "Settings"
- Look for "Domain" - it will look like `https://xxxxx.railway.app`
- Copy this URL - you'll need it in the next step!

---

## Step 3: Deploy Frontend to Vercel

### What is Vercel?
Vercel hosts your website so people can visit it on the internet.

### Instructions

**1. Go to Vercel**
- Open https://vercel.com in your browser
- Click "Sign Up"
- Sign up with your GitHub account (easiest)

**2. Import your project**
- Click "New Project"
- Click "Import Git Repository"
- Find and select `lloyds-pizza-cms`
- Click "Import"

**3. Configure the project**
- Under "Framework Preset", select "Vite"
- Under "Root Directory", select `frontend`
- Click "Deploy"
- Wait for deployment to finish (3-5 minutes)

**4. Get your website URL**
- After deployment, you'll see a message with your website URL
- It will look like `https://lloyds-pizza-cms.vercel.app`
- This is your public website!

---

## Step 4: Connect Everything

### Update the frontend to use your backend

**1. Update the API endpoint**
- Open the file: `frontend/src/App.jsx`
- Find the line that says `target: 'http://localhost:3000'`
- Replace it with your Railway URL from Step 2
- Save the file

**2. Deploy the updated frontend**
- Go to Vercel
- Click your project
- Click "Deployments"
- Click the three dots on the latest deployment
- Click "Redeploy"
- Wait for it to finish

**3. Test the connection**
- Go to your Vercel website URL
- You should see the Lloyd's Pizza homepage
- Click "Admin" in the top right
- You should see the login page

---

## Step 5: Create Client Login

### Create a separate username and password for your client

**1. Generate a secure password hash**
- Go to https://bcrypt.online
- Enter a password (e.g., `ClientPassword123`)
- Click "Hash"
- Copy the hash (long string)

**2. Update Railway variables**
- Go to Railway
- Click your project
- Click "Variables"
- Find `ADMIN_PASSWORD_HASH`
- Replace it with the hash you just copied
- Also update `ADMIN_USERNAME` to something like `client` or `lloyd`

**3. Test the login**
- Go to your website
- Click "Admin"
- Enter the username and password you just set
- You should see the admin dashboard!

---

## Testing Your Website

### Test the homepage
1. Go to your Vercel website URL
2. You should see:
   - Lloyd's Pizza header
   - Hero section with title
   - Menu section
   - About section
   - Contact section
   - Footer

### Test on mobile
1. Open your website on your phone
2. Everything should look good and be easy to tap

### Test the admin panel
1. Click "Admin" in the top right
2. Enter your client credentials
3. You should see the admin dashboard
4. Try editing some text
5. Click "Save Changes"
6. You should see "✅ Content saved successfully!"
7. Go back to the homepage
8. The changes should appear!

### Test logout
1. In the admin panel, click "Logout"
2. You should be sent back to the login page

---

## Troubleshooting

### "Page not found" error
- Make sure your Vercel deployment finished successfully
- Check that you updated the API endpoint correctly
- Try clearing your browser cache (Ctrl+Shift+Delete)

### Login doesn't work
- Make sure you entered the correct username and password
- Check that Railway variables are set correctly
- Make sure the Supabase credentials are correct

### Changes don't save
- Check that the admin panel shows no error messages
- Make sure you're connected to the internet
- Try refreshing the page

### Website looks broken on mobile
- Try a different browser
- Clear your browser cache
- Make sure the CSS files loaded correctly

### Backend not responding
- Go to Railway and check if the deployment is running
- Look at the logs for any errors
- Try redeploying the project

---

## What to Tell Your Client

Here's what to tell your client about using the website:

**"Your admin login is:**
- **Website**: https://your-vercel-url.vercel.app/admin/login
- **Username**: [the username you set]
- **Password**: [the password you set]

**To edit the website:**
1. Go to the admin login page
2. Enter your username and password
3. Edit any text you want to change
4. Click "Save Changes"
5. Changes appear immediately on the website

**Don't:**
- Share your password with anyone
- Click anything that looks confusing
- Change the website structure

**If something breaks:**
- Contact me and I'll fix it
- Don't try to fix it yourself"

---

## Next Steps

After deployment:

1. **Tell your client** - Share the admin login link and credentials
2. **Test with your client** - Have them log in and try editing
3. **Monitor the website** - Check it regularly to make sure everything works
4. **Keep backups** - Save your code in GitHub regularly

---

## Support

If you get stuck:
1. Check the troubleshooting section above
2. Look at the error messages carefully
3. Try redeploying the project
4. Contact the platform support (Vercel, Railway, or Supabase)

Good luck! Your website is now live! 🎉
