# Prasanth Kumar - Performance Test Engineer Portfolio

A modern, responsive portfolio website showcasing performance testing expertise and projects.

## Features

- 🎨 Modern, animated design with smooth scrolling
- 📱 Fully responsive (mobile, tablet, desktop)
- ⚡ Dynamic animations and interactions
- 📧 Contact form integration
- 📄 Resume download
- 🎯 Performance optimized

## Setup Instructions

### 1. Add Your Profile Photo
- Replace `profile.jpg` with your actual photo
- Recommended size: 500x500px (square)
- Formats: JPG, PNG, or WebP

### 2. Add Your Resume
- Add your resume PDF as `resume.pdf` in the root folder
- Or update the link in `index.html` to point to your resume location

### 3. Configure Contact Form
In `script.js`, replace `your-email@example.com` with your actual email:
```javascript
const response = await fetch('https://formsubmit.co/ajax/YOUR-EMAIL@example.com', {
```

**FormSubmit.co Setup:**
- First submission will send a confirmation email
- Click the confirmation link to activate
- No registration required, completely free

### 4. Update Personal Information
Edit `index.html` to update:
- Email address
- Phone number
- Location
- Social media links (LinkedIn, GitHub, Twitter)
- Experience details
- Project descriptions

## Deployment Options

### Option 1: GitHub Pages (Recommended)
```bash
# Initialize git repository
git init
git add .
git commit -m "Initial commit"

# Create repository on GitHub, then:
git remote add origin https://github.com/YOUR-USERNAME/portfolio.git
git branch -M main
git push -u origin main

# Enable GitHub Pages in repository settings
# Your site will be live at: https://YOUR-USERNAME.github.io/portfolio
```

### Option 2: Netlify
1. Drag and drop your project folder to [Netlify Drop](https://app.netlify.com/drop)
2. Your site goes live instantly with a custom URL
3. Optional: Connect to GitHub for automatic deployments

### Option 3: Vercel
```bash
# Install Vercel CLI
npm i -g vercel

# Deploy
vercel
```

### Option 4: Cloudflare Pages
1. Push code to GitHub
2. Go to [Cloudflare Pages](https://pages.cloudflare.com/)
3. Connect your repository
4. Deploy automatically

## File Structure
```
portfolio/
├── index.html          # Main HTML file
├── styles.css          # All styles and animations
├── script.js           # Interactive functionality
├── profile.jpg         # Your profile photo (add this)
├── resume.pdf          # Your resume (add this)
└── README.md           # This file
```

## Customization Tips

### Change Color Scheme
In `styles.css`, update the primary color:
```css
/* Replace #2563eb with your preferred color */
color: #2563eb;
background: #2563eb;
```

### Add More Sections
Follow the existing section structure in `index.html`:
```html
<section id="new-section" class="new-section">
    <div class="container">
        <h2 class="section-title">Section Title</h2>
        <!-- Your content -->
    </div>
</section>
```

### Modify Animations
Adjust animation speeds in `styles.css`:
```css
transition: all 0.3s ease; /* Change 0.3s to your preference */
```

## Browser Support
- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## License
Free to use and modify for personal projects.

## Contact
For questions or support, reach out via the contact form on the website.
