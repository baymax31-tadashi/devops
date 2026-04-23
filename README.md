# 📡 DevOps Attendance Tracker

A production-grade DevOps Attendance web application built using **AI Code Generation** (Claude AI) and deployed via **GitHub + Vercel**.

> **Assignment 3** | DevOps Engineering Course | Deadline: 30 April 2026

---

## 🚀 Live Demo

| Platform | URL |
|----------|-----|
| **Vercel** | https://devops-attendance-app.vercel.app |
| **Original App** | https://my-devops-attnd.web.app |

---

## ✨ Features

- 📊 **Real-time Dashboard** — Live attendance stats, present/absent/late counts
- ✅ **Mark Attendance** — Select student and mark present, late, or absent instantly
- 📅 **Calendar View** — Monthly attendance calendar with color-coded days
- 👥 **Students Page** — Full student list with search, filter, attendance %, notify
- 📈 **Reports Page** — Weekly trend chart, at-risk students, export CSV
- ⚙️ **Settings** — GitHub, Vercel, Firebase integrations panel
- 🚦 **CI/CD Pipeline** — Live pipeline status with animated progress (Build → Test → Docker → Deploy)
- 📥 **CSV Export** — Download attendance data as CSV

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | HTML5, CSS3, Vanilla JavaScript |
| Fonts | JetBrains Mono, Space Grotesk |
| Hosting | Vercel (auto-deploy from GitHub) |
| CI/CD | GitHub Actions |
| Backend (Original) | Firebase Firestore |
| Code Generator | Claude AI (claude.ai) |

---

## 📁 Project Structure

```
devops-attendance-app/
├── index.html          # Main single-page application (AI-generated)
├── README.md           # This file
└── .github/
    └── workflows/
        └── deploy.yml  # GitHub Actions auto-deploy to Vercel
```

---

## ⚡ Deploy Your Own

### Option 1: Vercel (Recommended — One Click)

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/your-username/devops-attendance-app)

### Option 2: Manual Deploy

```bash
# 1. Clone the repo
git clone https://github.com/<your-username>/devops-attendance-app.git
cd devops-attendance-app

# 2. Open locally
open index.html    # macOS
start index.html   # Windows

# 3. Deploy to Vercel
npm install -g vercel
vercel --prod
```

---

## 🔄 CI/CD Pipeline

Every push to `main` triggers automatic deployment via GitHub Actions:

```
Push to main
    ↓
GitHub Actions triggered
    ↓
Install Vercel CLI
    ↓
vercel --prod
    ↓
Live in ~30 seconds ✅
```

See `.github/workflows/deploy.yml` for the full workflow.

---

## 🤖 How This Was Built (AI Code Generation)

This app was generated using **Claude AI** at [claude.ai](https://claude.ai).

**Prompt used:**
> "Recreate the DevOps Attendance App at https://my-devops-attnd.web.app as a single HTML file. Include: real-time attendance dashboard with stats, mark attendance panel, monthly calendar view, CI/CD pipeline status panel, dark DevOps theme with JetBrains Mono font, and interactive toast notifications."

**Time to generate:** ~10 seconds  
**Lines of code:** ~600  
**Manual edits:** Minor styling tweaks only

---

## 📄 License

MIT — Free to use for educational purposes.

---

*Built with ❤️ using Claude AI | DevOps Course Assignment 3 | 2026*
