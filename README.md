# WorkHub - Team Workspace Platform

A comprehensive web application for team management with POS, time tracking, calendar, marketing tools, and team chat.

## Features

- 🔐 **Secure Authentication** - Admin-controlled user creation with 2FA via authenticator apps
- 💳 **Point of Sale** - Complete POS system with commission tracking
- ⏱️ **Time Tracker** - Track working hours with automatic logging
- 📅 **Calendar** - Event management with upcoming events view
- 📊 **Marketing Planner** - Campaign tracking with metrics
- 🎯 **Marketing Strategies** - Comprehensive marketing resource library
- 💬 **Team Chat** - Real-time team communication
- ⚡ **Quick Navigation** - Fast access floating menu

## Deployment to Vercel

### Option 1: Deploy via Vercel CLI (Recommended)

1. **Install Vercel CLI**
   ```bash
   npm install -g vercel
   ```

2. **Navigate to your project folder**
   ```bash
   cd /path/to/workhub
   ```

3. **Login to Vercel**
   ```bash
   vercel login
   ```

4. **Deploy**
   ```bash
   vercel
   ```
   
   Follow the prompts:
   - Set up and deploy? **Yes**
   - Which scope? **Select your account**
   - Link to existing project? **No**
   - Project name? **workhub** (or your preferred name)
   - In which directory is your code? **./** (current directory)
   - Want to modify settings? **No**

5. **Deploy to Production**
   ```bash
   vercel --prod
   ```

### Option 2: Deploy via GitHub + Vercel Dashboard

1. **Create a GitHub repository**
   - Go to https://github.com/new
   - Create a new repository named "workhub"

2. **Push your files to GitHub**
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/workhub.git
   git push -u origin main
   ```

3. **Deploy on Vercel**
   - Go to https://vercel.com
   - Click "Add New Project"
   - Import your GitHub repository
   - Click "Deploy"

### Option 3: Deploy via Vercel Dashboard (Drag & Drop)

1. Go to https://vercel.com/dashboard
2. Click "Add New" → "Project"
3. Drag and drop your project folder
4. Click "Deploy"

## Admin Setup

### Default Admin Password
- Password: `admin123`
- **IMPORTANT**: Change this in the code (line ~1323) before deployment!

### Creating User Accounts

1. Click "Admin Panel" on login page
2. Enter admin password
3. Create accounts with username and password
4. Save the 2FA secret generated for each user
5. Users add the 2FA secret to their authenticator app

### 2FA Setup for Users

Users need an authenticator app (Google Authenticator, Microsoft Authenticator, or Authy):

1. Open authenticator app
2. Add new account manually
3. Enter the 2FA secret provided by admin
4. Use the 6-digit code to login

## File Structure

```
workhub/
├── workspace-hub.html  # Main application file
├── index.html         # Redirect to main app
├── package.json       # Project metadata
├── vercel.json        # Vercel configuration
└── README.md          # This file
```

## Security Notes

1. **Change Admin Password** - Edit the `ADMIN_PASSWORD` constant in the code
2. **HTTPS Only** - Vercel provides automatic HTTPS
3. **2FA Secrets** - Store these securely and share with users via secure channels
4. **LocalStorage** - Data is stored in browser localStorage (client-side)

## Tech Stack

- React 18 (via CDN)
- QRCode.js for 2FA setup
- LocalStorage for data persistence
- TOTP (RFC 6238) for authentication
- CSS3 with custom variables

## Browser Support

- Chrome/Edge (latest)
- Firefox (latest)
- Safari (latest)

## License

MIT License

## Support

For issues or questions, please check the documentation or contact support.
