# Deploying EB Upholstery Solutions on GitHub Pages

Your website is ready to deploy! Follow these steps to go live.

## Step 1: Create a GitHub Account (if you don't have one)
- Go to https://github.com/join
- Sign up (free)
- Confirm your email

## Step 2: Create a New Repository
1. Log into GitHub
2. Click the **+** icon in the top right → **New repository**
3. Name it: `ebupholstery` (or any name you prefer)
4. Description: `"EB Upholstery Solutions — Vancouver upholstery services"`
5. Choose **Public** (required for free GitHub Pages)
6. ✅ Check: **"Add a README file"**
7. Click **Create repository**

## Step 3: Upload Your Files
1. In your new repo, click **Add file** → **Upload files**
2. Drag and drop this entire folder into the upload area:
   - `docs/index.html` (main landing page)
   - `docs/consultation-form.html` 
   - `docs/vancouver-upholstery-collective.html`
3. Add commit message: `"Initial site upload"`
4. Click **Commit changes**

## Step 4: Enable GitHub Pages
1. Go to **Settings** (top right of repo)
2. Left sidebar → **Pages**
3. Under "Build and deployment":
   - **Source**: Select `Deploy from a branch`
   - **Branch**: Select `main` and folder `/docs`
4. Click **Save**
5. GitHub will show a message: *"Your site is ready to be published at..."*

## Step 5: Access Your Live Site
- **Your site URL**: `https://YOUR-GITHUB-USERNAME.github.io/ebupholstery`
- Share this link! It's live within 1-2 minutes.
- Example: `https://janedoe.github.io/ebupholstery`

---

## Optional: Connect Your Custom Domain

If you have a domain (e.g., `ebupholsterysolutions.com`):

1. In repo **Settings** → **Pages**
2. Under "Custom domain", enter your domain
3. Click **Save**
4. Update your domain's DNS settings to point to GitHub Pages:
   - Go to your domain registrar (GoDaddy, Namesilo, etc.)
   - Update DNS records (A records or CNAME)
   - GitHub will provide exact instructions

---

## Updating Your Site

To make changes after deployment:

1. **On GitHub**: Click `docs/index.html` → Edit (pencil icon)
2. Make your changes
3. Click **Commit changes**
4. Site updates automatically within seconds

OR

2. **Locally**: Edit files → `git add .` → `git commit` → `git push`

---

## Form Submissions

Currently, form data is logged to the browser console. To collect leads:

### Option A: Use Formspree (Recommended)
1. Go to https://formspree.io/
2. Sign up (free)
3. Replace the form submission code in your HTML with Formspree's endpoint
4. Leads emailed automatically

### Option B: Use Netlify Forms
Same process, but requires Netlify instead of GitHub Pages.

### Option C: Use a Backend Service
Set up a backend API to handle form submissions (requires more setup).

---

## Troubleshooting

**Site not appearing?**
- Wait 1-2 minutes after enabling Pages
- Check that repo is **Public**, not Private
- Verify files are in the `/docs` folder

**Links not working?**
- Check file paths in HTML
- All links should be relative: `consultation-form.html` (not `/consultation-form.html`)

**Mobile not loading?**
- GitHub Pages is cached; try Ctrl+Shift+R (hard refresh)

---

## Next Steps

1. ✅ Deploy to GitHub Pages
2. Share your link on social media
3. Set up form submissions (Formspree or similar)
4. Add analytics (Google Analytics)
5. Consider custom domain when ready

Need help? Visit: https://docs.github.com/en/pages
