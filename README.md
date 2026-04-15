# EB Upholstery Solutions

Professional upholstery services marketplace connecting Vancouver clients with expert upholstery specialists.

## 🚀 Quick Deploy to GitHub Pages

See [DEPLOYMENT.md](DEPLOYMENT.md) for step-by-step hosting instructions.

**TL;DR:**
1. Create GitHub repo
2. Upload `/docs` folder
3. Enable Pages from `/docs` branch
4. Your site goes live at: `https://your-username.github.io/ebupholstery`

## 📁 Project Structure

```
├── docs/                          # GitHub Pages hosting folder
│   ├── index.html                 # Main landing page
│   ├── consultation-form.html     # Lead capture form
│   └── vancouver-upholstery-collective.html
├── eb-upholstery-solutions.html  # Source (copy to docs when updating)
├── consultation-form.html         # Source
├── vancouver-upholstery-collective.html  # Source
└── upholstery-lead-qualifier.skill
```

## 📄 Pages

1. **index.html** — Main landing page with:
   - Hero section with value proposition
   - Service categories (residential, antique, commercial, marine, auto)
   - How-it-works process
   - Two-step lead capture form
   - Trust indicators

2. **consultation-form.html** — Standalone consultation form
   - Photo upload (drag & drop)
   - Piece information
   - Style preferences
   - Success confirmation

3. **vancouver-upholstery-collective.html** — Secondary page (optional)

## 🔧 Form Integration

Current setup: Form data logged to browser console

To enable email notifications:
- **Formspree** (recommended): https://formspree.io/
- **Netlify Forms**: Switch to Netlify hosting
- **Custom backend**: Set up API endpoint

See DEPLOYMENT.md for details.

## 📱 Responsive Features

- Mobile-first design
- Touch-friendly forms
- Accessible (ARIA labels, keyboard nav)
- Email validation
- Phone validation

## 🎨 Color Scheme

- **Espresso**: `#2C1810` (primary dark)
- **Brass**: `#B8944F` (accent)
- **Linen**: `#F4EDE4` (light bg)
- **Sage**: `#6B7F5E` (success/trust)

## ✨ Recent Fixes

- ✅ Form validation (email/phone)
- ✅ Mobile responsive grid (trust section)
- ✅ Accessibility (aria-hidden, role=alert)
- ✅ Autocomplete attributes for faster form fills

## 📊 Next Steps

- [ ] Deploy to GitHub Pages
- [ ] Connect custom domain
- [ ] Set up form email notifications
- [ ] Add Google Analytics
- [ ] Create specialist dashboard
- [ ] Add CRM integration

## 📝 License

© 2026 EB Upholstery Solutions. All rights reserved.
