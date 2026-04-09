# Elyse Addison — Portfolio Website

A professional multi-page portfolio website built with HTML, CSS, and vanilla JavaScript.

## Pages
- `index.html` — Home / Hero
- `about.html` — About Me, Education, Awards, Skills
- `experience.html` — Work Experience & Co-Curricular Activities
- `projects.html` — Engineering Projects & Research
- `contact.html` — Contact Form & Info

## Deploying to GitHub Pages

### Step 1: Create a GitHub repository
1. Go to [github.com](https://github.com) and create a **new repository**
2. Name it `elyse-addison-portfolio` (or any name you like)
3. Make it **Public**
4. Do NOT initialise with a README (we'll push our files)

### Step 2: Upload your files
Upload ALL these files to the repository:
- `index.html`
- `about.html`
- `experience.html`
- `projects.html`
- `contact.html`
- `style.css`
- `main.js`

You can drag and drop them into GitHub's web interface, or use Git commands:
```bash
git init
git add .
git commit -m "Initial portfolio"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git
git push -u origin main
```

### Step 3: Enable GitHub Pages
1. Go to your repository → **Settings**
2. Click **Pages** in the left sidebar
3. Under "Source", select **Deploy from a branch**
4. Set branch to `main`, folder to `/ (root)`
5. Click **Save**

Your site will be live at:
`https://YOUR_USERNAME.github.io/YOUR_REPO/`

### Step 4 (Optional): Add a profile photo
Replace the initials placeholder in `about.html`:
- Add your photo as `photo.jpg` to the repo
- In `about.html`, replace:
  ```html
  <div class="about-img-placeholder">
    <span class="initials-large">EIA</span>
  </div>
  ```
  With:
  ```html
  <img src="photo.jpg" alt="Elyse Addison" style="width:100%;height:100%;object-fit:cover;" />
  ```

## Customisation Tips
- Update contact details if they change in `contact.html`, `index.html`, `about.html`, `experience.html`, `projects.html`
- Add your photo (see Step 4 above)
- Add new projects by duplicating a `project-full` div in `projects.html`
- Update colors in `style.css` under `:root` CSS variables
