# Abhishek Raj — Portfolio v2

Dark, animated developer portfolio built with **React + Vite**, styled like devharsh2k4.com. Deploy-ready for **Netlify**.

## ✨ Features
- Custom animated cursor (dot + trailing ring)
- Typing effect hero with floating tech chips
- Animated counters (repos, internships, projects)
- Scroll-reveal on every section
- Scrollspy navbar with active underline
- Skills marquee ticker
- Services, Projects, Experience, Skills, Education, Contact
- Mobile responsive

## 🚀 Deploy to Netlify

### Option A — Drag & Drop (instant)
```bash
npm install
npm run build
# Drag the dist/ folder to app.netlify.com/drop
```

### Option B — GitHub auto-deploy (recommended)
1. Push this folder to a GitHub repo
2. Go to netlify.com → **Add new site → Import from Git**
3. Select your repo — settings auto-detected from `netlify.toml`
4. Click **Deploy** ✅

Every `git push` triggers an automatic redeploy.

## 🛠️ Local dev
```bash
npm install
npm run dev
# Open http://localhost:5173
```

## ✏️ Update your content
All data lives in **one file**: `src/data.js`

Edit that to change name, links, projects, experience, skills, education — no component changes needed.

## 📁 Structure
```
src/
  components/
    Cursor.jsx       Custom mouse cursor
    Navbar.jsx       Sticky nav + scrollspy
    Hero.jsx         Typing effect + floating chips
    Services.jsx     6 service cards
    Projects.jsx     3 project cards
    Experience.jsx   Timeline layout
    Skills.jsx       Skill bars + marquee
    Education.jsx    Education cards
    Contact.jsx      Contact info + socials
    Footer.jsx
  data.js            ← Edit this file!
  App.jsx
  index.css
  main.jsx
```
