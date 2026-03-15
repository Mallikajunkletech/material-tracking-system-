# Deployment Guide: GitHub Pages

To make the Smart Construction Material Tracking System accessible on mobile devices site-wide, you can host the application for free using GitHub Pages. 

Since all data securely resides in the user's LocalStorage, no backend database setup is required. The system runs flawlessly as a static web app.

## Step-by-Step Deployment (Using GitHub Web Interface)

**Step 1: Create a GitHub Repository**
1. Log in to your GitHub account (create one at https://github.com if you don't have one).
2. Click the **+** (plus) icon in the navigation bar and select **New repository**.
3. Name your repository something memorable, e.g., `smart-construction-tracker`.
4. Leave it as **Public** (required for free GitHub Pages hosting).
5. Click **Create repository**.

**Step 2: Upload Files**
1. On the repository setup page, click the link: **"uploading an existing file"**.
2. Drag and drop all the files from your local `smart_construction_web` folder into the browser. Ensure you include:
   - `index.html`
   - `dashboard.html`
   - `add-material.html`
   - `material.html`
   - `reports.html`
   - The entire `assets` folder (containing `css/style.css` and `js/utils.js`).
3. Once the files finish uploading, scroll down, optionally write a commit message like "Initial commit for frontend", and press **Commit changes**.

**Step 3: Enable GitHub Pages**
1. In your new repository, click the **Settings** tab.
2. In the left sidebar, click **Pages**.
3. Under the **Build and deployment** section, look for **Source** and ensure "Deploy from a branch" is selected.
4. Under **Branch**, select `main` (or `master`) from the dropdown, leave the folder as `/ (root)`, and hit **Save**.

**Step 4: Access Your App**
1. GitHub will take 1-2 minutes to deploy.
2. At the top of the Pages settings page, you will eventually see: *“Your site is live at https://[your-username].github.io/smart-construction-tracker/”*
3. Open this link on your mobile phone or tablet browser!

## The Mobile QR Workflow in Production

Because the Web Application automatically detects its domain:
1. When you add "Cement" on `add-material.html` via your deployed site, the generated QR Code will **automatically inject** the live GitHub Pages URL (e.g., `https://[your-username].github.io/smart-construction-tracker/material.html?id=M001`).
2. Print this QR code and attach it to the cement batch at the site.
3. The site engineer only needs to open their phone's native camera and scan the QR.
4. Their phone will instantly open your live webpage straight to the Material Update form (prompting for the `admin@123` login first if they aren't logged in).
