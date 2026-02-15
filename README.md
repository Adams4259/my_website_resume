# 📘 README.md - Adam Echwa Portfolio Website

# 👨‍💻 Adam Echwa | Statistician & Data Analyst Portfolio

![Portfolio Preview](https://via.placeholder.com/1200x600/6c5ce7/ffffff?text=Adam+Echwa+Portfolio)

## 📋 Overview

This is a professional portfolio website for **Adam Echwa**, a Graduate Statistician and Data Analyst based in Kenya. The website showcases my skills, experience, education, and provides a way for potential employers or collaborators to contact me.

**Live Demo:** [https://adam-echwa.github.io](https://adam-echwa.github.io) *(Update with your actual URL after deployment)*

---

## ✨ Features

### 🎯 Complete Portfolio Sections
- **Hero Section** - Introduction with name, title, and contact information
- **About Me** - Career objective and professional summary
- **Core Competencies** - 8 key skills with icon cards
- **Professional Experience** - 4 roles with descriptions and bullet points
- **Education** - Academic background and coursework
- **Languages** - English, Swahili, and Turkana with fluency levels
- **Interests** - Professional interests as colorful tags
- **Contact** - Working contact form and contact details

### 🛠 Technical Features
- ✅ Fully responsive design (works on mobile, tablet, desktop)
- ✅ Smooth scrolling navigation
- ✅ Interactive hover effects on cards
- ✅ Working contact form with Formspree integration
- ✅ Modern gradient color scheme
- ✅ Bootstrap 5 framework
- ✅ Font Awesome icons
- ✅ Google Poppins font

---

## 🚀 Technologies Used

| Technology | Purpose |
|------------|---------|
| **HTML5** | Structure and content |
| **CSS3** | Styling and animations |
| **Bootstrap 5** | Responsive layout and components |
| **Font Awesome 6** | Icons throughout the site |
| **Google Fonts** | Poppins font family |
| **Formspree** | Contact form backend |
| **JavaScript** | Smooth scrolling and form handling |

---

## 📂 File Structure

```
adam-echwa-portfolio/
│
├── index.html          # Main website file (all code in one file)
├── README.md           # This documentation file
└── assets/             # (Optional - for images if you add them)
    └── images/         # Profile photos, project screenshots
```

*Note: This is a single-page HTML website with all CSS and JavaScript included in the same file.*

---

## 🔧 Installation & Setup

### Local Development

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/adam-echwa-portfolio.git
   cd adam-echwa-portfolio
   ```

2. **Open locally**
   - Simply open `index.html` in any web browser
   - No build process or dependencies required

3. **Make edits**
   - Edit the `index.html` file directly
   - Refresh browser to see changes

### Deploy to GitHub Pages

1. **Create a repository** named `yourusername.github.io`
2. **Upload** your `index.html` file
3. **Enable GitHub Pages** in repository Settings
4. **Your site will be live at** `https://yourusername.github.io`

### Deploy to Netlify (Easier)

1. Go to [Netlify](https://netlify.com)
2. Drag and drop your project folder
3. Get a live URL instantly

---

## 📧 Contact Form Setup

The contact form uses **Formspree** to send messages to your email:

1. **Current endpoint:** `https://formspree.io/f/xykdwlld`
2. **Messages go to:** adamsechwa18@gmail.com
3. **To change the email:**
   - Go to [Formspree.io](https://formspree.io)
   - Sign in with your email
   - Create a new form
   - Replace the `action` URL in the form tag

```html
<form id="contactForm" action="https://formspree.io/f/YOUR-NEW-ENDPOINT" method="POST">
```

---

## 🎨 Customization Guide

### Update Personal Information

| Section | Location in Code | What to Change |
|---------|------------------|----------------|
| **Name** | Line ~180 | `<a class="navbar-brand" href="#">Adam Echwa</a>` |
| **Hero Title** | Line ~215 | `<h1>Adam Echwa</h1>` |
| **Location** | Line ~219 | `<p><i class="fas fa-map-marker-alt"></i> Nairobi, Kenya</p>` |
| **Email** | Line ~220 | `adamsechwa18@gmail.com` |
| **Phone** | Line ~221 | `+254 716 632 313` |
| **About Text** | Line ~255 | Update the paragraph in `.objective-box` |
| **Experience** | Lines ~300-370 | Update dates, companies, and bullet points |
| **Education** | Lines ~390-395 | Update degree and university |
| **Contact Info** | Lines ~450-470 | Update location, email, phone |

### Change Colors

The main colors are defined in the CSS. Find these lines:

```css
:root {
    --primary-color: #6c5ce7;  /* Main purple color */
    --secondary-color: #a8a5e6; /* Lighter purple */
}

/* Or find specific color values like: */
background: #6c5ce7;  /* Buttons and accents */
background: linear-gradient(135deg, #6c5ce7, #a8a5e6); /* Hero section */
```

---

## 📱 Responsive Breakpoints

The website is fully responsive with these breakpoints:

| Device | Screen Width | Adjustments |
|--------|--------------|-------------|
| **Desktop** | > 992px | Full layout, horizontal navigation |
| **Tablet** | 768px - 992px | Adjusted font sizes, stacked columns |
| **Mobile** | < 768px | Stacked layout, smaller text, hamburger menu |

---

## 🧪 Testing

Tested and working on:
- ✅ Google Chrome (latest)
- ✅ Mozilla Firefox (latest)
- ✅ Safari (latest)
- ✅ Microsoft Edge (latest)
- ✅ Mobile Chrome (Android)
- ✅ Mobile Safari (iOS)
- ✅ Responsive design on all screen sizes
- ✅ Contact form submission
- ✅ Smooth scrolling navigation

---

## 🔍 SEO & Meta Tags

The website includes basic meta tags for better search engine visibility:

```html
<title>Adam Echwa | Statistician & Data Analyst</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

*Optional: Add more meta tags for better SEO:*
```html
<meta name="description" content="Adam Echwa - Graduate Statistician and Data Analyst based in Kenya. Specializing in data collection, analysis, and reporting.">
<meta name="keywords" content="Statistician, Data Analyst, Kenya, R Programming, SPSS, Excel, Monitoring and Evaluation">
<meta name="author" content="Adam Echwa">
```

---

## 📄 License

This project is open source and available under the **MIT License**.

```
MIT License

Copyright (c) 2026 Adam Echwa

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files...
```

---

## 🤝 Connect With Me

- **Email:** [adamsechwa18@gmail.com](mailto:adamsechwa18@gmail.com)
- **Phone:** +254 716 632 313
- **Location:** Nairobi / Kakuma, Kenya
- **GitHub:** [github.com/adamechwa](https://github.com/adamechwa)
- **LinkedIn:** [linkedin.com/in/adamechwa](https://linkedin.com/in/adamechwa)
- **Twitter:** [@adamechwa](https://twitter.com/adamechwa)
- **Kaggle:** [kaggle.com/adamechwa](https://kaggle.com/adamechwa)

---

## 🙏 Acknowledgments

- **Bootstrap Team** - For the amazing framework
- **Font Awesome** - For the icons
- **Google Fonts** - For the Poppins font
- **Formspree** - For the form backend service
- **University of Nairobi** - For my education and foundation

---

## 📊 Project Status

✅ **Complete** - Ready for deployment  
✅ **Fully Functional** - All features working  
✅ **Mobile Responsive** - Works on all devices  
✅ **Contact Form** - Sends messages to email  
✅ **Ready for Production** - Deploy anywhere  

---

## 🚀 Quick Deploy Commands

```bash
# GitHub Pages
git init
git add .
git commit -m "Initial commit: Adam Echwa Portfolio"
git remote add origin https://github.com/adamechwa/adamechwa.github.io.git
git push -u origin main

# Netlify (drag and drop)
# Just drag your folder to https://app.netlify.com
```

---

## 📝 Version History

| Version | Date | Changes |
|---------|------|---------|
| v1.0.0 | Feb 2026 | Initial release - Complete portfolio with working contact form |

---

## 📞 Support

For questions, suggestions, or issues:
- **Email:** adamsechwa18@gmail.com
- **GitHub Issues:** [Create an issue](https://github.com/adamechwa/adamechwa-portfolio/issues)

---

**Made with ❤️ in Kenya** 🇰🇪


