# MyHub — Personal Project Portfolio

A central hub for all your websites, hosted on GitHub Pages.

## 📁 File Structure

```
myhub/
├── index.html        ← Your homepage (don't touch this)
├── projects.js       ← ADD YOUR PROJECTS HERE
└── projects/
    ├── sample.html   ← Example project
    ├── project2.html ← Your next project
    └── ...
```

## ➕ How to Add a New Project

1. **Save your project** HTML file into the `/projects/` folder  
   e.g. `projects/my-calculator.html`

2. **Open `projects.js`** and add a new entry:

```js
{
  title: "My Calculator",
  description: "A simple calculator I built.",
  file: "projects/my-calculator.html",
  tags: ["HTML", "JavaScript"],
  date: "2024-03-01",
  color: "#22c55e"   // Pick any hex color for the card accent
},
```

3. **Push to GitHub** — your new card appears on the hub instantly!

## 🚀 Deploy on GitHub Pages

1. Create a new GitHub repository (e.g. `myhub`)
2. Push all these files to the `main` branch
3. Go to **Settings → Pages → Source → main branch**
4. Your hub will be live at `https://yourusername.github.io/myhub`

## 🔙 Back + Download Buttons in Your Projects

Add these two snippets near the top of each project page:

```html
<!-- Back to Hub -->
<a href="../index.html" style="position:fixed;top:1rem;left:1rem;background:rgba(0,0,0,0.5);color:white;padding:0.4rem 0.8rem;border-radius:6px;text-decoration:none;">← Back to Hub</a>

<!-- Download this page -->
<a href="your-file.html" download="your-file.html" style="position:fixed;top:1rem;right:1rem;background:#7c3aed;color:white;padding:0.4rem 0.8rem;border-radius:6px;text-decoration:none;">⬇ Download</a>
```
