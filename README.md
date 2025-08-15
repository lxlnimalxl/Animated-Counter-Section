# 📊 Animated Counter Section

A clean and modern **Animated Counter Section** built with **HTML, CSS, jQuery, and Font Awesome**. Perfect for showcasing statistics, achievements, or milestones with engaging animations.

---

## ✨ Features

* **🎯 Animated Number Counter:** Numbers count up dynamically using `counterUp.js`.
* **📱 Responsive Layout:** Flexible design adapts to all screen sizes.
* **🎨 Stylish Gradient Background:** Eye-catching linear gradient for visual appeal.
* **💎 Font Awesome Icons:** Adds meaningful, stylish icons to each stat.
* **⚡ Smooth Animation:** Powered by jQuery and Waypoints.

---

## 📂 File Structure

```
animated-counter/
├── 📄 index.html        # HTML structure
├── 🎨 style.css        # Styling for layout and colors
└── 📦 libs             # External libraries loaded via CDN (jQuery, counterUp, waypoints)
```

---

## 🛠 Technologies Used

* **HTML5** – Markup structure
* **CSS3** – Styling and gradients
* **jQuery** – DOM manipulation and event handling
* **Counter-Up.js** – Counter animation
* **Waypoints.js** – Detects when elements are in view
* **Font Awesome 5.5** – Icons for each counter

---

## 🚀 How to Use

1. Clone or download the repository.
2. Open `index.html` in your browser.
3. Scroll to the counter section — numbers will animate automatically.

---

## 📜 Customization

* **Change Numbers:** Update the `.num` div content in `index.html`.
* **Change Icons:** Replace the `<i>` tag classes with other Font Awesome icons.
* **Colors & Gradient:** Edit the `background` property in `.counting-sec` inside `style.css`.
* **Animation Speed:** Adjust `delay` and `time` in the `.counterUp()` call in `index.html`.

Example:

```javascript
$(".num").counterUp({
    delay: 20,  // milliseconds between increments
    time: 2000 // total animation duration in ms
});
```

---

## 📱 Browser Support

Works in all modern browsers that support **JavaScript** and **CSS3**.

---

## 📄 License

MIT — Free to use and modify.
