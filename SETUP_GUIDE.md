# 🚀 GitHub Pages Setup Guide

Your privacy policy files are ready! Follow these steps to publish them online.

## 📌 Important Note

**You are NOT pushing your app's source code to GitHub!**

This repository contains ONLY your privacy policy HTML file. Your actual iOS app code (ETAApp/Across El Paso) stays completely private on your machine. You're simply hosting the privacy policy webpage that Apple requires for App Store submission.

## ✅ What's Already Done

- ✅ Created `index.html` with beautiful, responsive privacy policy
- ✅ Created `README.md` for the repository
- ✅ Initialized git repository
- ✅ Made initial commit

## 📋 Steps to Complete (10-15 minutes)

### Step 1: Create GitHub Repository

1. Go to https://github.com and sign in
2. Click the **"+"** icon (top right) → **"New repository"**
3. Fill in:
   - **Repository name:** `across-el-paso-privacy`
   - **Description:** "Privacy Policy for Across El Paso iOS app"
   - **Public** ✓ (required for free GitHub Pages)
   - **DO NOT** initialize with README (you already have one)
4. Click **"Create repository"**

### Step 2: Push Privacy Policy to GitHub

Copy and run these commands in Terminal (one at a time):

```bash
cd /Users/rvara/projects/across-el-paso-privacy

# Add your GitHub repository as remote
git remote add origin https://github.com/YOUR_USERNAME/across-el-paso-privacy.git

# Push the privacy policy files
git branch -M main
git push -u origin main
```

**Replace `YOUR_USERNAME` with your actual GitHub username!**

**What's being pushed:** Only `index.html`, `README.md`, and this guide — NO app source code!

### Step 3: Enable GitHub Pages

1. Go to your repository on GitHub
2. Click **"Settings"** tab
3. Click **"Pages"** in the left sidebar
4. Under "Source":
   - Select **"Deploy from a branch"**
   - Branch: **main**
   - Folder: **/ (root)**
5. Click **"Save"**

### Step 4: Wait for Deployment (2-3 minutes)

GitHub will build and deploy your site automatically. You'll see a message:
> "Your site is live at https://YOUR_USERNAME.github.io/across-el-paso-privacy/"

### Step 5: Verify Your Privacy Policy

1. Open: `https://YOUR_USERNAME.github.io/across-el-paso-privacy/`
2. You should see your beautiful privacy policy with:
   - Green gradient background
   - White content card
   - All sections properly formatted
3. Test on mobile - it's fully responsive!

### Step 6: Use the URL in Your App

**Privacy Policy URL for App Store Connect:**
```
https://YOUR_USERNAME.github.io/across-el-paso-privacy/
```

Copy this URL and:
1. Add it to **App Store Connect** when submitting your app
2. Optionally add a link in your app's Help or Settings section

---

## 🎨 Customization (Optional)

### Change Colors
Edit `index.html` and modify the CSS in the `<style>` section:

```css
/* Line 18 - Background gradient */
background: linear-gradient(135deg, #YOUR_COLOR_1 0%, #YOUR_COLOR_2 100%);

/* Line 32 - Heading color */
color: #YOUR_COLOR;
```

### Update Contact Email
Change `support@acrosselpaso.com` to your actual email (line 249 in index.html)

### Update Support Email in README
Edit `README.md` line 33 with your real email

---

## 🔄 Making Changes Later

If you need to update your privacy policy:

```bash
cd /Users/rvara/projects/across-el-paso-privacy

# Edit index.html as needed
# Then commit and push:

git add .
git commit -m "Update privacy policy"
git push
```

Changes will be live in 2-3 minutes!

---

## 📱 Mobile Preview

Your privacy policy looks great on:
- ✅ iPhone (all sizes)
- ✅ iPad
- ✅ Desktop browsers
- ✅ Dark mode compatible

---

## ✨ What Your Privacy Policy Includes

- Clear, readable layout with professional design
- Mint green gradient matching your app's theme
- All required Apple App Store sections
- GDPR/CCPA compliance information
- Mobile-responsive design
- Professional contact information section

---

## 🆘 Troubleshooting

### "Remote origin already exists"
```bash
git remote remove origin
git remote add origin https://github.com/YOUR_USERNAME/across-el-paso-privacy.git
```

### "Authentication failed"
Use a Personal Access Token instead of password:
1. GitHub → Settings → Developer settings → Personal access tokens → Tokens (classic)
2. Generate new token with 'repo' scope
3. Use token as password when pushing

### GitHub Pages not showing
- Wait 3-5 minutes for first deployment
- Check GitHub Actions tab for build status
- Ensure repository is public

---

## 🎉 You're Done!

Once your privacy policy is live:

1. ✅ Copy the URL: `https://YOUR_USERNAME.github.io/across-el-paso-privacy/`
2. ✅ Add to App Store Connect during app submission
3. ✅ Test that it loads properly in a browser
4. ✅ Optionally add link in your app's Help section

**Your app is now ready for App Store submission! 🚀**

---

*Need help? Check GitHub Pages docs: https://docs.github.com/pages*
