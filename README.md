# Trimakeshwar Enterprise - Company Website

Professional static website for business development and client presentations.

## Features

- **Modern Design** - Professional look inspired by leading staffing companies like Quess Corp
- **Fully Responsive** - Works on desktop, tablet, and mobile devices
- **Key Sections**:
  - Hero with company stats
  - About Us
  - Services (6 service categories)
  - Industries Served
  - Why Choose Us
  - Client Showcase (6 sample clients)
  - Contact Form
  - Footer with links

## Files

- `index.html` - Main HTML structure
- `styles.css` - All styling (CSS)

## GitHub Pages Deployment

1. Create a new GitHub repository (e.g., `trimakeshwar-website`)
2. Push this folder's contents to the repository
3. Go to **Settings** → **Pages**
4. Under "Source", select **Deploy from a branch**
5. Choose `main` branch and `/ (root)` folder
6. Click Save

Your site will be live at: `https://[username].github.io/trimakeshwar-website/`

## Quick Commands

```bash
cd trimakeshwar-website
git init
git add .
git commit -m "Initial website"
git branch -M main
git remote add origin https://github.com/[username]/trimakeshwar-website.git
git push -u origin main
```

## Customization Guide

### Update Contact Info
In `index.html`, search for and replace:
- `contact@trimakeshwar.com` → your actual email
- `+91-XXXXXXXXXX` → your actual phone
- `[City, State, India]` → your actual location

### Update Statistics
In the hero section, modify the stat numbers:
- Workers Deployed
- Active Contracts
- Years Experience

### Update Client List
Replace "Company A", "Company B" etc. with actual client names in the clients section.

### Change Colors
Edit the CSS variables in `styles.css`:
```css
:root {
    --primary: #0f4c81;    /* Main blue color */
    --accent: #f59e0b;     /* Accent orange/amber */
}
```

