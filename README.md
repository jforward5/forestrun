# Forest Run - Landing Page

This is the official landing page for Forest Run, a premium endless runner iOS game.

## 🚀 Deploying to GitHub Pages

### Option 1: Using GitHub Website (Easiest - No Command Line)

1. **Create a GitHub account** (if you don't have one)
   - Go to https://github.com
   - Click "Sign up"

2. **Create a new repository**
   - Click the "+" icon in the top right
   - Select "New repository"
   - Name it: `forestrun` (or `forestrun-landing-page`)
   - Make it **Public**
   - Don't initialize with README (we already have files)
   - Click "Create repository"

3. **Upload files**
   - On your new repository page, click "uploading an existing file"
   - Drag and drop these files:
     - `index.html`
     - `styles.css`
     - `privacy.html`
     - `background_forest.png`
     - `README.md`
   - Click "Commit changes"

4. **Enable GitHub Pages**
   - Go to your repository settings (click "Settings" tab)
   - Scroll down to "Pages" in the left sidebar
   - Under "Source", select "Deploy from a branch"
   - Under "Branch", select `main` and `/ (root)`
   - Click "Save"

5. **Get your URL**
   - Wait 1-2 minutes
   - Your site will be live at: `https://yourusername.github.io/forestrun/`
   - GitHub will show the URL at the top of the Pages settings

### Option 2: Using Command Line (For Git Users)

```bash
# Navigate to the landing-page folder
cd /Users/Joel/Documents/JBITPRO/Software/Games/ForestRun/landing-page

# Initialize git repository
git init

# Add all files
git add .

# Commit files
git commit -m "Initial commit: Forest Run landing page"

# Add your GitHub repository as remote (replace YOUR_USERNAME)
git remote add origin https://github.com/YOUR_USERNAME/forestrun.git

# Push to GitHub
git branch -M main
git push -u origin main
```

Then follow steps 4-5 from Option 1 to enable GitHub Pages.

### Option 3: Using GitHub Desktop (GUI)

1. Download GitHub Desktop: https://desktop.github.com
2. Sign in with your GitHub account
3. Click "File" → "Add Local Repository"
4. Select the `landing-page` folder
5. Click "Publish repository"
6. Follow steps 4-5 from Option 1

## 🌐 Custom Domain (Optional)

If you want to use a custom domain like `forestrun.com`:

1. Purchase domain from Namecheap, Google Domains, etc.
2. In GitHub Pages settings, add your custom domain
3. Update your DNS settings (GitHub will show instructions)

Free subdomain works great too: `yourusername.github.io/forestrun`

## 📝 Updating the Site

To update content:

1. Edit the files locally
2. Go to your GitHub repository
3. Click on the file you want to update
4. Click the pencil icon to edit
5. Make changes
6. Click "Commit changes"
7. Site updates automatically in 1-2 minutes

## 🎨 Customization

### Changing Colors
Edit `styles.css` and update these colors:
- Primary green: `#2D5F4C`
- Secondary green: `#4A9F8F`
- Sky blue: `#87CEEB`

### Adding Screenshots
1. Add image files to your repository
2. In `index.html`, add an images section:
```html
<section class="screenshots">
    <img src="screenshot1.png" alt="Forest Run gameplay">
    <img src="screenshot2.png" alt="Forest Run menu">
</section>
```

### Changing Text
Edit `index.html` directly - all content is clearly labeled with comments.

## 📧 Support Email

Update the support email in:
- `index.html` (footer)
- `privacy.html` (contact section)

Replace `support@jbitpro.com` with your actual support email.

## 📱 App Store Link

The App Store link is already configured:
- https://apps.apple.com/us/app/forest-run/id6757683875

## ✨ Features

- ✅ Fully responsive (mobile, tablet, desktop)
- ✅ Beautiful animations and effects
- ✅ SEO optimized
- ✅ Fast loading
- ✅ No external dependencies
- ✅ Privacy policy included
- ✅ App Store badge integration

## 🆓 Cost

**Completely Free!**
- GitHub Pages: Free forever
- No hosting fees
- No hidden costs
- Unlimited bandwidth

## 🔧 Troubleshooting

**Site not showing up?**
- Wait 2-3 minutes after enabling GitHub Pages
- Check that repository is Public
- Verify `index.html` is in the root folder

**Changes not appearing?**
- GitHub Pages can take 1-2 minutes to rebuild
- Clear your browser cache (Cmd+Shift+R on Mac)

**Need help?**
- GitHub Pages Documentation: https://docs.github.com/en/pages
- GitHub Support: https://support.github.com

## 📄 License

This landing page is for Forest Run by JBITPRO.

---

**Ready to deploy?** Follow Option 1 above - it takes less than 5 minutes!
