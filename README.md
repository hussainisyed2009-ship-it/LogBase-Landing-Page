# LogBase — Landing Page

A fast, lightweight, standalone static landing page for **LogBase** designed to be deployed on **GitHub Pages**, while your main Flask web app runs on **AWS Elastic Beanstalk**.

---

## 📁 File Structure

```text
landing-page/
├── index.html     # Main landing page markup (Hero, Features, How It Works, CTA)
├── style.css      # Dark mode styling matching DESIGN.md & Morgan School palette
├── script.js      # Mobile navigation toggle & smooth scrolling
└── README.md      # Deployment guide
```

---

## ⚙️ Quick Setup & Configuration

Before deploying, open `index.html` and update the action links to point to your live AWS app domain:

1. Open `index.html`
2. Search for `your-aws-app.elasticbeanstalk.com`
3. Replace with your real AWS Elastic Beanstalk URL or custom domain (e.g. `app.logbase.com`):
   - **Sign In**: `https://your-aws-domain.com/login`
   - **Sign Up**: `https://your-aws-domain.com/sign-up`

---

## 🚀 How to Deploy to GitHub Pages (Free)

### Step 1: Create a new GitHub Repository
1. Go to [GitHub.com](https://github.com) and click **New repository**.
2. Name it `logbase-landing` (or `yourusername.github.io`).
3. Leave it **Public** and do not add a README (you already have one).

### Step 2: Push this folder to GitHub
Open your terminal, navigate into this `landing-page` folder, and run:

```bash
cd /Users/taha/Desktop/Coding/Read-A-Lot/landing-page

git init
git add .
git commit -m "Initial commit: LogBase landing page"
git branch -M main
git remote add origin https://github.com/<your-username>/logbase-landing.git
git push -u origin main
```

### Step 3: Turn on GitHub Pages
1. Go to your repository on GitHub.
2. Click **Settings** $\rightarrow$ **Pages** (in the left sidebar).
3. Under **Build and deployment** $\rightarrow$ **Source**: Select `Deploy from a branch`.
4. Choose Branch: `main` and folder `/ (root)`.
5. Click **Save**.

Your landing page will be live in ~60 seconds at:
`https://<your-username>.github.io/logbase-landing`
