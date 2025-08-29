# Arch Smokers - Customer Feedback Form

A modern, responsive customer feedback webpage designed specifically for Arch Smokers restaurant. This form captures customer experiences and ratings while maintaining the brand's visual identity.

## Features

- **Brand-Consistent Design**: Matches the Arch Smokers menu aesthetic with maroon and gold color scheme
- **Responsive Layout**: Works perfectly on desktop, tablet, and mobile devices
- **Comprehensive Feedback**: Collects ratings for overall experience, food quality, and service
- **User-Friendly Interface**: Modern form design with smooth animations and interactions
- **Accessibility**: Proper form labels and keyboard navigation support

## Form Fields

- **Customer Information**: Name, email, phone number
- **Visit Details**: Date of visit, items ordered
- **Ratings**: Overall rating, food quality, service quality (1-5 stars)
- **Feedback**: Detailed experience description
- **Recommendation**: Likelihood to recommend to others

## Hosting Options

### Option 1: GitHub Pages (Recommended - Free)
1. Create a GitHub repository named `arch-smokers-feedback`
2. Upload all files to the repository
3. Go to Settings > Pages
4. Select "Deploy from a branch" and choose "main"
5. Your site will be available at `https://yourusername.github.io/arch-smokers-feedback`

**Quick Setup Commands:**
```bash
git init
git add .
git commit -m "Initial commit - Arch Smokers feedback form"
git branch -M main
git remote add origin https://github.com/yourusername/arch-smokers-feedback.git
git push -u origin main
```

### Option 2: Netlify (Free)
1. Go to [netlify.com](https://netlify.com)
2. Drag and drop the `index.html` file to deploy
3. Get a custom URL instantly
4. Optionally connect your own domain

### Option 3: Vercel (Free)
1. Go to [vercel.com](https://vercel.com)
2. Create an account and new project
3. Upload the `index.html` file
4. Deploy with one click

### Option 4: Traditional Web Hosting
Upload the `index.html` file to any web hosting service (GoDaddy, Bluehost, etc.)

## Backend Integration

Currently, the form simulates submission. To collect actual feedback, you'll need to integrate with a backend service:

### Option 1: Formspree (Already Integrated!)
✅ **Your Formspree integration is already set up!**
- Form endpoint: `https://formspree.io/f/xkgvjggj`
- All feedback will be sent to your Formspree dashboard
- You'll receive email notifications for each submission

**To view submissions:**
1. Go to [formspree.io](https://formspree.io)
2. Log into your account
3. Check your form dashboard for new submissions

### Option 2: Google Forms
1. Create a Google Form with matching fields
2. Use the form's action URL in the HTML

### Option 3: Custom Backend
- Set up a server (Node.js, PHP, Python, etc.)
- Create an endpoint to receive form data
- Update the form action to point to your endpoint

## Customization

### Colors
The main colors used are:
- **Primary Red**: `#8B0000` (Dark Red)
- **Secondary Red**: `#A52A2A` (Indian Red)
- **Gold**: `#FFD700` (Golden Yellow)
- **White**: `#FFFFFF`
- **Black**: `#333333`

### Fonts
- **Brand Name**: Playfair Display (serif)
- **Tagline**: Dancing Script (cursive)
- **Body Text**: Inter (sans-serif)

### Logo
Replace the emoji logo with your actual logo:
1. Add your logo image to the project
2. Update the logo section in the HTML:
   ```html
   <div class="logo">
       <img src="path/to/your/logo.png" alt="Arch Smokers Logo" style="width: 80px; height: 80px;">
   </div>
   ```

### Menu Items
Update the meal type dropdown to match your current menu items in the HTML file.

## Browser Compatibility

- Chrome (recommended)
- Firefox
- Safari
- Edge
- Mobile browsers (iOS Safari, Chrome Mobile)

## Performance

- Single HTML file with embedded CSS and JavaScript
- Optimized for fast loading
- Minimal external dependencies (only Google Fonts)
- Responsive images and animations

## Security Considerations

- Form validation on both client and server side
- HTTPS recommended for production
- Consider adding CAPTCHA for spam prevention
- Implement rate limiting on the backend

## Support

For customization or technical support, you can:
1. Modify the HTML/CSS directly
2. Use browser developer tools to test changes
3. Validate HTML at [validator.w3.org](https://validator.w3.org)

## License

This template is created for Arch Smokers. Feel free to modify and use for your restaurant's feedback collection needs.

---

**Arch Smokers**  
17 NATIONALWAY SHOPPING CTR  
Friday & Saturday: 5:30 PM - 10:00 PM
