# NEXOVATE'27 website

## Run locally in VS Code
1. Open this folder in VS Code (File > Open Folder).
2. Install the Live Server extension.
3. Right-click `index.html` > Open with Live Server.

## Deploy to Netlify
This is a static HTML, CSS and JavaScript site. `netlify.toml` sets this folder as the publish directory; no build command or redirect is required.

### Netlify Drop
1. Sign in to Netlify and open [Netlify Drop](https://app.netlify.com/drop).
2. Drag the complete `NEXOVATE27_VSCode_Starter` folder onto the drop area. It must include `index.html`, `style.css`, `visuals.css`, `script.js`, `netlify.toml` and the complete `assets` folder.
3. Wait for deployment to finish. Open the site URL shown in the Netlify dashboard; it will be a public `*.netlify.app` address. You can set a site name in the dashboard to customize the subdomain.

### GitHub integration
1. Push the contents of this folder to the root of a GitHub repository.
2. In Netlify, choose **Add new site** > **Import an existing project**, connect the repository and deploy.
3. Leave the build command empty and set the publish directory to `.` if Netlify asks. The deployed homepage is `index.html`.
4. Open the public `*.netlify.app` URL from the Netlify site dashboard.

To confirm it is public, open that URL on another device using a different network (for example, mobile data). Do not use `127.0.0.1`; that address refers only to the current device.

### If deployed images are missing
The image paths are relative to the project root and point to files in `assets/`. If the page shows image alt text or missing card visuals, redeploy the complete project folder rather than only the top-level HTML/CSS/JavaScript files. For GitHub deploys, confirm the `assets/` files are committed and the publish directory is `.`. After redeploying, check that `<your-site-url>/assets/hero-core.svg` opens successfully; a 404 means the deployed output still does not contain the `assets/` folder.

## Included
- Home, About, Events, Workshops, Schedule, Contact and Registration sections.
- Responsive dark/neon visual styling.
- Locally stored Unsplash photos plus an original SVG hero illustration; the Unsplash photos are distributed under the [Unsplash License](https://unsplash.com/license).
- Event filters and event-to-registration selection.
- Form validation, team member fields, confirmation and printable receipt.
- Demo registration storage in browser localStorage.

## Important
This is a frontend demo, not a production registration backend. Registration data is saved only in the submitting browser and device; it is not collected by Netlify or shared with event organizers. The contact form displays a demo confirmation but does not send email. Connect a secure backend or form service before collecting real registrations or contact requests. No secret keys or credentials are needed in this static frontend. Event names, team limits, date, venue and contact details are placeholders; replace them with official details.
