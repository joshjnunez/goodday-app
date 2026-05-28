# GOOD Day Framework Tracker 🚀

A fun, interactive web application to track your daily productivity using the GOOD Day Framework. Track points across 4 categories and assess your day's performance in real-time!

## Features

- **4 Activity Categories**: Generate Pipeline, Organize Accounts, Open Doors, Document & Debrief
- **Real-time Scoring**: See your points add up instantly as you complete tasks
- **Day Status Tracking**: Automatically categorizes your day (Off Day, Solid Day, GOOD Day, Elite Day)
- **Activity Log**: Track what you've accomplished throughout the day
- **Local Storage**: Your progress is saved in your browser - no server needed!
- **Fun Animations**: Confetti celebrations when you hit milestones
- **Team Ready**: Each team member's data stays private in their own browser

## Scoring System

### Generate Pipeline 🚀
- 50 Dials Made: 1 point
- 1 Meeting Booked: 3 points
- 1 Email Sent: 0.5 points

### Organize Your Accounts 📊
- Build Out 1 Org Chart: 1 point
- Update 1 Account Map: 1 point
- 1 Call Prep: 1 point

### Open Doors 🚪
- 1 LinkedIn Post: 1 point
- 1 Referral Ask: 2 points
- 1 Intro Request: 3 points

### Document & Debrief 📝
- 1 CRM Entry: 1 point
- 1 Pipeline Review: 2 points

### Daily Score Guide 🎯
- **0-6 points**: Off Day 😴
- **7-9 points**: Solid Day 👍
- **10-12 points**: GOOD Day 🔥
- **13+ points**: Elite Day 🏆

## Tech Stack

- **Alpine.js**: Lightweight reactive framework (~15KB)
- **Tailwind CSS**: Utility-first CSS framework
- **Vanilla JavaScript**: No build process required
- **Local Storage**: Browser-based persistence

## Local Development

1. Clone the repository
2. Open `index.html` in your browser, or
3. Run a local server:
   ```bash
   python3 -m http.server 8000
   ```
4. Navigate to `http://localhost:8000`

## Deploy to GitHub Pages

### Option 1: Using GitHub CLI (Recommended)

```bash
# Initialize git repo
git init
git add .
git commit -m "Initial commit"

# Create GitHub repo and push
gh repo create goodday-app --public --source=. --remote=origin
git push -u origin main

# Enable GitHub Pages
gh api repos/:owner/goodday-app/pages -X PUT -f source.branch=main
```

### Option 2: Manual Setup

1. **Create a new GitHub repository** (make it public so your team can access it)

2. **Push your code**:
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/goodday-app.git
   git push -u origin main
   ```

3. **Enable GitHub Pages**:
   - Go to your repository on GitHub
   - Click **Settings** → **Pages**
   - Under **Source**, select **Deploy from a branch**
   - Choose **main** branch and **/ (root)** directory
   - Click **Save**

4. **Access your app**:
   - Wait 1-2 minutes for deployment
   - Visit `https://YOUR_USERNAME.github.io/goodday-app/`

## Sharing with Your Team

Since the app uses local storage, each team member's data stays private in their browser. Simply share the GitHub Pages URL with your team, and everyone can track their own progress independently!

## Resetting Your Day

- Click the "Reset Day" button at the bottom of the Activity Log
- The app automatically resets if you open it on a new day
- Your data persists across browser sessions until you reset

## Privacy

- All data is stored locally in your browser using localStorage
- No data is sent to any server
- Each user's progress is completely private

## License

MIT License - Feel free to use and modify for your team!

---

Built with ❤️ using Alpine.js and Tailwind CSS
