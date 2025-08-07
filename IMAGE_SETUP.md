# Adding Your Photos to the Website

## 📸 **Step 1: Prepare Your Images**

You need to add your actual photos to the website. Based on the images you provided, you should:

1. **Save your first photo** (the portrait shot) as `chef-portrait.jpg`
2. **Save your second photo** (the full-body shot) as `chef-kitchen.jpg`

## 📁 **Step 2: File Placement**

Place both image files in the same folder as your `index.html` file:

```
your-portfolio-folder/
├── index.html
├── styles.css
├── script.js
├── tailwind-config.js
├── chef-portrait.jpg    ← Add your portrait photo here
├── chef-kitchen.jpg     ← Add your full-body photo here
└── README.md
```

## 🖼️ **Step 3: Image Requirements**

For maximum clarity and quality, your images should be:
- **Format**: JPG (high quality) or PNG
- **Size**: Minimum 1200x800 pixels (larger is better for clarity)
- **Quality**: High resolution, sharp, clear images
- **Aspect Ratio**: 4:3 or 16:9 works best
- **File Size**: Under 2MB each for optimal loading
- **Resolution**: At least 72 DPI for web display

## 🔧 **Step 4: Alternative File Names**

If you want to use different file names, update the HTML:

1. Open `index.html`
2. Find these lines:
   ```html
   <img src="chef-portrait.jpg" alt="Kashyap Joshi - Professional Chef Portrait">
   <img src="chef-kitchen.jpg" alt="Kashyap Joshi - Kitchen Professional">
   ```
3. Change the `src` attributes to match your actual file names

## 🎨 **Step 5: Image Optimization for Maximum Clarity**

For the best photo quality:
- **Don't over-compress** - keep file sizes between 500KB-2MB
- **Use high-quality JPG** - 90-95% quality setting
- **Avoid heavy compression** - it can make photos blurry
- **Test on different screens** - ensure clarity on all devices
- **Use tools like**: Photoshop, GIMP, or online tools like Squoosh.app

## ✅ **Step 6: Test**

After adding the images:
1. Open `index.html` in your web browser
2. Your photos should now appear in the hero section
3. The animations and hover effects will work with your real photos

## 🆘 **Troubleshooting**

If images don't show:
- Check file names match exactly (case-sensitive)
- Ensure files are in the same folder as index.html
- Try refreshing the browser (Ctrl+F5 or Cmd+Shift+R)
- Check browser console for errors (F12)

## 📱 **Mobile Optimization**

The images will automatically:
- Scale properly on mobile devices
- Maintain aspect ratio
- Load with smooth animations
- Work with touch interactions 