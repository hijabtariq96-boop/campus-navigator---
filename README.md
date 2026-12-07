# Smart Campus Navigator — Emerson University Multan

A responsive, static website built with HTML, CSS and JavaScript. It is suitable for GitHub Pages and does not require a server or API key.

## Files
- `index.html` — Home page
- `explore.html` — Explore Campus page, route selection and location directory
- `style.css` — Responsive navy-blue and gold design
- `app.js` — Navigation, search, room selection and route-selection interactions
- `data.js` — Campus locations and the information transcribed from the supplied notes
- `assets/campus-hero.jpg` — Hero image crop from the available campus design reference

## Run locally
Open `index.html` in a browser. For best results, use VS Code Live Server.

## Publish on GitHub Pages
1. Create a GitHub repository.
2. Upload all files and the `assets` folder while keeping the folder structure unchanged.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then Save.
6. Wait for GitHub Pages to publish the site and open the provided URL.

## Important data note
The location directory includes information transcribed from the project notes. Unknown or unclear room labels are not guessed. Exact walking distances, travel times and turn-by-turn routes are not enabled because verified latitude/longitude coordinates and campus pathway data were not available in the files accessible for this build. The map panel is explicitly labelled as illustrative and not to scale. Add verified coordinates and a real campus map before presenting it as an accurate navigation map.

## Update campus information
Edit `data.js`. Each location has `name`, `type`, `building`, `rooms`, `offices`, and `details`. Keep unknown fields as empty arrays or clear notes rather than inventing values.
