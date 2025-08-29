# 🚀 Deployment Guide - Arch Smokers Feedback Form

## Quick GitHub Pages Setup

### Step 1: Create GitHub Repository
1. Go to [github.com](https://github.com)
2. Click "New repository"
3. Name it: `arch-smokers-feedback`
4. Make it **Public** (required for free GitHub Pages)
5. Don't initialize with README (we already have one)

### Step 2: Upload Files
1. Clone the repository to your computer:
   ```bash
   git clone https://github.com/yourusername/arch-smokers-feedback.git
   cd arch-smokers-feedback
   ```

2. Copy all files from your current project:
   - `index.html`
   - `README.md`
   - `.gitignore`
   - `.github/workflows/deploy.yml`

3. Commit and push:
   ```bash
   git add .
   git commit -m "Initial commit - Arch Smokers feedback form"
   git push origin main
   ```

### Step 3: Enable GitHub Pages
1. Go to your repository on GitHub
2. Click **Settings** tab
3. Scroll down to **Pages** section
4. Under **Source**, select **Deploy from a branch**
5. Choose **main** branch
6. Click **Save**

### Step 4: Your Site is Live!
- URL: `https://yourusername.github.io/arch-smokers-feedback`
- It may take a few minutes to deploy
- Check the **Actions** tab to see deployment progress

## Testing Your Form

1. **Visit your live site**
2. **Fill out the feedback form**
3. **Submit the form**
4. **Check your Formspree dashboard** for the submission
5. **Verify email notifications** are working

## Custom Domain (Optional)

If you want a custom domain like `feedback.archsmokers.com`:

1. In GitHub Pages settings, add your custom domain
2. Update DNS records with your domain provider
3. Add a `CNAME` file to your repository with your domain

## Troubleshooting

### Form Not Working?
- Check Formspree dashboard for errors
- Verify the form action URL is correct
- Test with a simple submission first

### Page Not Loading?
- Check GitHub Actions for deployment errors
- Ensure repository is public
- Wait 5-10 minutes for initial deployment

### Need Help?
- Check GitHub Pages documentation
- Review Formspree setup guide
- Contact GitHub support if needed

---

**Your feedback form is now ready to collect customer feedback! 🎉**
