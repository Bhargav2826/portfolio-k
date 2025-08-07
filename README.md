# Kashyap Joshi - Culinary Portfolio

A modern, responsive portfolio website showcasing Kashyap Joshi's culinary expertise and hotel management background. Built with HTML, CSS, JavaScript, and Tailwind CSS.

## 🍳 Features

### Design & User Experience
- **Responsive Design**: Fully responsive across all devices (mobile, tablet, desktop)
- **Modern UI**: Clean, professional design with culinary-themed color scheme
- **Smooth Animations**: Fade-in effects, skill bar animations, and hover interactions
- **Accessibility**: Semantic HTML and keyboard navigation support

### Sections
1. **Hero Section**: Eye-catching introduction with call-to-action buttons
2. **About**: Personal story and hotel management expertise
3. **Experience**: Professional timeline and achievements
4. **Skills**: Interactive skill bars and expertise areas
5. **Portfolio**: Showcase of culinary work and projects
6. **Contact**: Contact form with validation and social media links

### Interactive Features
- **Mobile Menu**: Hamburger menu for mobile devices
- **Smooth Scrolling**: Navigation links with smooth scroll behavior
- **Form Validation**: Contact form with email validation and success messages
- **Scroll Animations**: Elements animate as they come into view
- **Skill Bars**: Animated progress bars for skills
- **Navigation Highlighting**: Active section highlighting in navigation

## 📁 Project Structure

```
kashyap-portfolio/
├── index.html          # Main HTML file
├── styles.css          # Custom CSS styles
├── script.js           # JavaScript functionality
├── tailwind-config.js  # Tailwind CSS configuration
└── README.md           # Project documentation
```

## 🛠️ Technologies Used

- **HTML5**: Semantic markup and structure
- **CSS3**: Custom styles and animations
- **JavaScript (ES6+)**: Interactive functionality
- **Tailwind CSS**: Utility-first CSS framework
- **Font Awesome**: Icons
- **Google Fonts**: Poppins font family

## 🚀 Getting Started

### Prerequisites
- A modern web browser
- No build tools required (uses CDN for Tailwind CSS)

### Installation
1. Clone or download the project files
2. Open `index.html` in your web browser
3. The website should load with all features working

### Local Development
For development, you can use any local server:

```bash
# Using Python 3
python -m http.server 8000

# Using Node.js (if you have http-server installed)
npx http-server

# Using PHP
php -S localhost:8000
```

Then visit `http://localhost:8000` in your browser.

## 🎨 Customization

### Colors
The color scheme is defined in `tailwind-config.js` under the `culinary` color palette:
- Primary: Orange/Amber tones (#ed751a)
- Secondary: Warm browns and creams
- Accent: Deep orange (#de5a10)

### Content
To customize the content:
1. **Personal Information**: Update the hero section and contact details in `index.html`
2. **Experience**: Modify the experience section with your work history
3. **Skills**: Adjust skill percentages and expertise areas
4. **Portfolio**: Replace portfolio items with your own projects

### Styling
- **Custom CSS**: Add styles in `styles.css`
- **Tailwind Classes**: Use Tailwind utility classes in HTML
- **Animations**: Modify animation timings in CSS

## 📱 Responsive Breakpoints

- **Mobile**: < 768px
- **Tablet**: 768px - 1024px
- **Desktop**: > 1024px

## 🔧 JavaScript Features

### Core Functions
- `initMobileMenu()`: Mobile navigation toggle
- `initSmoothScrolling()`: Smooth scroll navigation
- `initScrollAnimations()`: Intersection Observer for animations
- `initSkillBars()`: Animated skill bars
- `initContactForm()`: Form handling and validation
- `initNavigationHighlight()`: Active section highlighting
- `initPortfolioCards()`: Portfolio card hover effects

### Form Validation
- Required field validation
- Email format validation
- Success/error notifications
- Loading states

### Performance Optimizations
- Debounced scroll events
- Lazy loading for images
- Intersection Observer for animations
- Efficient event handling

## 🌐 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## 📧 Contact Information

**Kashyap Joshi**
- Email: kashyap.joshi@email.com
- Phone: +91 98765 43210
- Location: Mumbai, Maharashtra, India

## 📄 License

This project is created for Kashyap Joshi's personal portfolio. All rights reserved.

## 🤝 Contributing

This is a personal portfolio project. For suggestions or improvements, please contact Kashyap Joshi directly.

## 📝 Notes

- The contact form currently simulates submission (no backend integration)
- Social media links are placeholder URLs
- Images are represented with Font Awesome icons (replace with actual photos)
- All animations are CSS-based for optimal performance

---

**Built with ❤️ for showcasing culinary excellence and hotel management expertise** 