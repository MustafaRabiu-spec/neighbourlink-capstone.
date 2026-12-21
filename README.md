# NeighbourLink Community Service

A small responsive, multi-section website for **NeighbourLink**, a fictional community service that connects residents with neighbour support, shared green spaces, skills exchange and local events.

## Project files

- `index.html` — page structure and content.
- `styles.css` — styling, responsive layouts, interactive states and reduced-motion support.
- `README.md` — project information, limitations and handover notes.
- `viewport-evidence.md` — viewport check record and completion status.
- `revision-record.md` — focused issue, branch and pull-request-style record.

## Run locally

1. Download or clone the project.
2. Open the project folder in VS Code.
3. Open `index.html` in a browser, or use the Live Server extension.
4. Resize the browser or use Chrome DevTools Device Mode to check the required widths.

No build tools or package installation are required.

## Page sections

1. Header and navigation.
2. Hero introduction.
3. About NeighbourLink.
4. Community services.
5. Sample events.
6. Contact / demonstration signup.
7. Footer.

## Contact form limitation

The signup form is **demonstration only**. It is not connected to a backend or form service, does not send enquiries or subscriptions, and does not store submitted information. The button is intentionally non-submitting. Do not enter real personal information.

## Responsive checks

The required viewport widths are 360px, 768px and 1280px. The CSS includes responsive breakpoints and fluid sizing intended to support these widths.

**Evidence status:** The project has not been run in a browser by the authoring environment. The `viewport-evidence.md` file contains the checks to perform and a results table to complete after testing. Do not treat the expected layout notes as verified test results.

## Accessibility and interaction

- Semantic landmarks and headings are used.
- A skip link is provided.
- Navigation and form controls are keyboard reachable.
- Visible `:focus-visible` styling is included.
- Reduced-motion preferences are respected.
- The signup form limitation is disclosed next to the form and in this README.

## Repository and live site

This project is supplied as a deployment-ready folder. No public repository or live deployment has been created as part of this handover.

After creating a GitHub repository, add its URL here:

- Repository: `Add your repository URL`

After enabling GitHub Pages, add the public URL here:

- Live site: `Add your GitHub Pages URL`

## Suggested GitHub Pages deployment

1. Create a new GitHub repository.
2. Add `index.html`, `styles.css` and the Markdown documentation files to the repository root.
3. Commit and push the files.
4. In the repository, open **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**.
6. Select the `main` branch and `/ (root)`, then save.
7. Wait for GitHub Pages to publish and open the generated public URL.
8. Replace the placeholder repository and live-site entries above with the real addresses.

## Handover note

This is a front-end demonstration project. The form is not functional, and responsive results must be recorded only after the browser checks have actually been completed.
