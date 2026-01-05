# How to Add More Pages to This GitHub Pages Site

## Quick Steps

### 1. Create a New HTML File
Create a new `.html` file in the repository root directory:
```bash
# Example: creating a new page called "newpage.html"
touch newpage.html
```

### 2. Add Your Content
Edit the HTML file with your content. You can copy the structure from `index.html` as a template.

### 3. Commit and Push Changes
```bash
git add .
git commit -m "Add new page: description"
git push
```

### 4. Access Your New Page
Your new page will be available at:
```
https://kenhuangus.github.io/mhc-learning-tool/newpage.html
```

## Detailed Instructions

### File Structure
```
mhc-learning-tool/
├── index.html          # Main page (default landing page)
├── mhc.html            # Alternative page
├── newpage.html        # Your new page
├── morepages.md        # This instruction file
└── other-files...
```

### Linking Between Pages
Add links in your HTML files to navigate between pages:
```html
<a href="index.html">Home</a>
<a href="newpage.html">New Page</a>
```

### Using a Consistent Style
Copy the `<style>` section from `index.html` to maintain consistent styling across pages.

### Git Commands Reference

**Check current status:**
```bash
git status
```

**Add all changes:**
```bash
git add .
```

**Commit with message:**
```bash
git commit -m "Your commit message"
```

**Push to GitHub:**
```bash
git push
```

**Pull latest changes:**
```bash
git pull
```

### Deployment Notes
- GitHub Pages automatically deploys from the `master` branch
- Changes typically take 1-2 minutes to appear live
- Check deployment status at: https://github.com/kenhuangus/mhc-learning-tool/actions

### Troubleshooting

**404 Error:**
- Ensure the file is named correctly (case-sensitive)
- Make sure changes are pushed to GitHub
- Wait 1-2 minutes for deployment

**Page not updating:**
- Clear browser cache or use incognito mode
- Verify the push was successful: `git log`
- Check GitHub Actions for deployment status

## Example: Adding a New Interactive Tool

1. Create `newtool.html`
2. Copy structure from `index.html`
3. Modify the content inside `<div class="container">`
4. Add JavaScript functions in `<script>` section
5. Commit and push

```bash
git add newtool.html
git commit -m "Add new interactive tool"
git push
```

Your new tool will be live at:
`https://kenhuangus.github.io/mhc-learning-tool/newtool.html`
