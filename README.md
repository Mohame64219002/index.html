# Money and Banking Slides

This is a static presentation website (HTML + CSS + JavaScript).

## Project Structure

- `index.html` - Main website file (GitHub Pages entry point)
- `assets/bg-finance.jpeg` - Background image 1
- `assets/bg-growth.jpeg` - Background image 2

## Upload to GitHub

1. Create a new repository on GitHub.
2. Open terminal in this folder.
3. Run:

```bash
git init
git add .
git commit -m "Initial website upload"
git branch -M main
git remote add origin https://github.com/<your-username>/<your-repo>.git
git push -u origin main
```

## Enable GitHub Pages

1. Open your repository on GitHub.
2. Go to `Settings` -> `Pages`.
3. Under `Build and deployment`:
   - Source: `Deploy from a branch`
   - Branch: `main`
   - Folder: `/ (root)`
4. Save and wait 1-2 minutes.

Your site URL will be:

`https://<your-username>.github.io/<your-repo>/`

## Local Preview (optional)

```bash
python -m http.server 5500
```

Then open:

`http://localhost:5500`
