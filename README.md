# Origo Primary School Website - Deployment Guide

## Quick Deploy to Netlify (3 Easy Methods)

### Method 1: Netlify Drop (Easiest - No Account Required Initially)
1. Go to [https://app.netlify.com/drop](https://app.netlify.com/drop)
2. Drag and drop the entire `origo-site` folder onto the page
3. Your site will be live instantly with a random URL
4. Sign up for a free Netlify account to claim your site and get a custom domain

### Method 2: Netlify Dashboard (Recommended)
1. Sign up for a free account at [https://www.netlify.com](https://www.netlify.com)
2. Click "Add new site" → "Deploy manually"
3. Drag and drop the `origo-site` folder
4. Your site will be live at `https://[random-name].netlify.app`
5. You can change the site name in Settings → Site details → Change site name

### Method 3: Netlify CLI (For Developers)
1. Install Netlify CLI: `npm install -g netlify-cli`
2. Navigate to the site folder: `cd origo-site`
3. Login to Netlify: `netlify login`
4. Deploy: `netlify deploy --prod`
5. Follow the prompts to create a new site

## Files Included
- `index.html` - Main website file
- `LOGO_ORIGO.png` - School logo
- `README.md` - This file

## Custom Domain (Optional)
After deploying, you can add a custom domain (like www.origoprimary.edu.na) in your Netlify site settings:
1. Go to Site settings → Domain management
2. Click "Add custom domain"
3. Follow the instructions to update your DNS records

## Support
For Netlify support, visit: [https://docs.netlify.com](https://docs.netlify.com)

---
**Origo Primary School**  
Block B, Rehoboth, Namibia  
Miss Beverley Benz, Principal
