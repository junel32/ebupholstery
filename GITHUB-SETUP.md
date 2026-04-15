# GitHub Pages Deployment Checklist

## Before You Start
- [ ] GitHub account created
- [ ] Git installed on your computer (download from git-scm.com if needed)

## Quick Setup Commands (Windows PowerShell)

Run these commands in the project folder to initialize Git:

```powershell
# Navigate to the project folder
cd "c:\Users\w2b by arrodev\Downloads\EB Upholstery Solutions"

# Initialize Git repo locally
git init

# Add all files
git add .

# Create initial commit
git commit -m "Initial commit - EB Upholstery Solutions"

# Add GitHub remote (replace YOUR-USERNAME with your actual GitHub username)
git remote add origin https://github.com/YOUR-USERNAME/ebupholstery.git

# Push to GitHub
git branch -M main
git push -u origin main
```

## On GitHub.com

1. Create new repo at: https://github.com/new
   - Name: `ebupholstery`
   - Public (required for free Pages)
   - Initialize with README ✓

2. Go to **Settings** → **Pages**
   - Source: `Deploy from a branch`
   - Branch: `main`/`/docs`
   - Save

3. Visit: `https://YOUR-USERNAME.github.io/ebupholstery` in ~1 minute

## Your Live URL Will Be:
```
https://YOUR-GITHUB-USERNAME.github.io/ebupholstery
```

## Update Site After Deployment

After files are on GitHub, to make changes:

```powershell
# Edit your files locally

# Add changes
git add .

# Commit
git commit -m "Update: [describe changes]"

# Push to GitHub (automatically deploys)
git push
```

---

## Need Git?
Download: https://git-scm.com/download/win

## Need GitHub Account?
Sign up free: https://github.com/join
