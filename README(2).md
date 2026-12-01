# FFGlory Reseller — Render Static Site

This repository is prepared for GitHub → Render deployment as a **Static Site**.

## Files
- `index.html` — website entry point
- `style.css` — combined styles
- `app.js` — frontend application logic
- `render.yaml` — Render Blueprint configuration

## Deploy using Render
1. Upload all files in this folder to the **root** of a GitHub repository.
2. Open Render and choose **New → Static Site** (or **New → Blueprint** to use `render.yaml`).
3. Connect the GitHub repository and select your deployment branch (usually `main`).
4. If creating a Static Site manually:
   - Build Command: `echo "No build step required"`
   - Publish Directory: `.`
5. Click **Create Static Site** / **Deploy**. Render will publish the site and redeploy after future pushes to the connected branch.

## Important limitations
- This package is a browser-based frontend. Render Static Site only hosts HTML/CSS/JS; it does not run a private backend.
- The app currently stores much of its state in each visitor's browser (`localStorage`), so users do not share one central account/database.
- The FFGlory API key and Master Key were deliberately blanked in this package. Do **not** put private API credentials in `app.js`, HTML, or any other public frontend file. Use a server-side backend (for example, a Render Web Service) to keep those credentials private.
- The original uploaded source contained API credentials. Treat those credentials as exposed and rotate/regenerate them with the API provider before using the service.
- The current admin passcode in the frontend is only a demo gate; it is visible to anyone who inspects the JavaScript and is not secure authentication.
- Google sign-in requires the deployed Render domain to be added to Firebase Authentication's authorized domains. Configure Firebase Auth and security rules separately.
- The browser may block direct calls to the FFGlory API because of CORS. A backend proxy is needed for reliable and secure API access.
