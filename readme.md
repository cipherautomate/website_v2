# Cipher Automate Website

A professional static website for Cipher Automate - AI automation and workflow solutions.

## 🚀 Features

- **Responsive Design**: Works perfectly on desktop, tablet, and mobile devices
- **Modern UI**: Clean, professional design with gradient effects and smooth animations
- **SEO Optimized**: Proper meta tags and semantic HTML structure
- **Fast Loading**: Optimized CSS and JavaScript with no external dependencies
- **Contact Form**: Fully functional contact form using Formspree
- **Accessibility**: ARIA labels and keyboard navigation support

## 📁 Project Structure

```
/
├── index.html              # Homepage
├── about.html              # About page
├── services.html           # Services page
├── projects.html           # Projects portfolio
├── blog.html              # Blog listing page
├── contact.html           # Contact page with form
├── assets/
│   ├── css/
│   │   └── style.css      # Main stylesheet
│   ├── js/
│   │   └── script.js      # Main JavaScript file
│   └── images/
│       └── company logo.png   # Company logo
```

## 🛠️ Setup Instructions

### 1. Clone or Download
Download all files and maintain the folder structure as shown above.

### 2. Add Your Logo
Place your `company logo.png` file in the `assets/images/` directory.

### 3. Configure Formspree (Contact Form)

To enable the contact form:

1. Go to [Formspree.io](https://formspree.io) and create a free account
2. Create a new form and copy your form ID
3. Open `contact.html` and replace `YOUR_FORMSPREE_ID` with your actual form ID:

```html
<form class="contact-form" action="https://formspree.io/f/YOUR_FORMSPREE_ID" method="POST">
```

Example:
```html
<form class="contact-form" action="https://formspree.io/f/mbjpzgqr" method="POST">
```

### 4. Update Social Links

Edit the social media links in the footer of all HTML files:

- LinkedIn: Replace `https://linkedin.com` with your LinkedIn profile URL
- GitHub: Replace `https://github.com` with your GitHub profile URL
- Email: Update `contact@cipherautomate.com` with your actual email

### 5. Deploy to GitHub Pages

1. Create a new repository on GitHub
2. Push all files to the repository:

```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git
git push -u origin main
```

3. Go to repository Settings → Pages
4. Select branch: `main`, folder: `/ (root)`
5. Click Save
6. Your site will be live at: `https://YOUR_USERNAME.github.io/YOUR_REPO/`

## 🎨 Customization

### Colors
Edit CSS variables in `assets/css/style.css`:

```css
:root {
    --blue-400: #60a5fa;
    --blue-500: #3b82f6;
    --purple-400: #c084fc;
    --purple-600: #9333ea;
    --gray-300: #d1d5db;
    --gray-400: #9ca3af;
    --gray-800: #1f2937;
    --gray-900: #111827;
    --black: #000000;
}
```

### Content
Update the text content in each HTML file to match your business information.

### Fonts
The site uses Google's Inter font. To change fonts, update the Google Fonts link in the `<head>` section of each HTML file.

## 📱 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## ⚡ Performance

- **No jQuery or heavy frameworks** - Pure vanilla JavaScript
- **Optimized CSS** - Minimal and efficient styles
- **Fast loading** - No external dependencies except Google Fonts
- **Lazy loading** - Images load only when needed

## 🔧 Testing Locally

To test the website locally:

1. **Option 1: Using Python**
```bash
# Python 3
python -m http.server 8000

# Python 2
python -m SimpleHTTPServer 8000
```

2. **Option 2: Using Node.js**
```bash
npx http-server
```

3. **Option 3: Using VS Code**
Install the "Live Server" extension and click "Go Live"

Then open `http://localhost:8000` in your browser.

## 📧 Contact Form Testing

Before going live, test your contact form:

1. Fill out all required fields
2. Submit the form
3. Check your Formspree dashboard to confirm the submission
4. Verify you receive email notifications

## 🚨 Important Notes

- **Logo Path**: Ensure your logo file is named exactly `company logo.png` or update all references in HTML files
- **Formspree ID**: Don't forget to replace `YOUR_FORMSPREE_ID` in `contact.html`
- **Social Links**: Update all social media links before going live
- **Email Address**: Update the contact email in all HTML files

## 📋 File Checklist

Before deploying, make sure you have:

- [ ] Added your logo to `assets/images/company logo.png`
- [ ] Replaced Formspree form ID in `contact.html`
- [ ] Updated LinkedIn URL in all HTML files
- [ ] Updated GitHub URL in all HTML files
- [ ] Updated email address in all HTML files
- [ ] Tested the contact form
- [ ] Tested on mobile devices
- [ ] Checked all internal links work

## 🎯 Quick Start Guide

1. **Download all files** and create the folder structure
2. **Add your logo** to `assets/images/`
3. **Set up Formspree** and update the form ID
4. **Update social links** in footer sections
5. **Test locally** using Python or Live Server
6. **Deploy to GitHub Pages** following the instructions above

## 📝 License

This project is for Cipher Automate. All rights reserved.

## 🆘 Support

For issues or questions, contact: cipherautomate@gmail.com

---

**Built with ❤️ for Cipher Automate**

*Decrypting Complexity. Automating Success.*