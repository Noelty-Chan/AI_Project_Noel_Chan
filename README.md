# Inspo Quote
**Project by Noel Chan**

Inspo Quote turns inspirational quotes into customizable images for personal reflection or sharing. It brings themed quotes, fitting landscape or architectural wallpapers, and image formatting controls together in one place. Users can create an account, save quote images to a collection, download them later, and restore removed quotes for up to 30 days.

## Features
- 200 built-in quotes grouped by theme.
- 200 unique landscape, nature, architecture, building, and space wallpaper IDs served from Unsplash.
- Live preview after all customization choices are selected. A chosen background remains fixed until the user changes it.
- Image dimensions, resolution, font, and quote color controls, with image downloads.
- Separate Firebase Authentication sign-in and account creation page.
- Saved collection with download, remove, restore, and 30-day removal retention.
- Responsive desktop, tablet, and mobile layouts.

## Tools and services
| Tool or service | Use in the project |
| --- | --- |
| HTML, CSS, and JavaScript ES modules | Pages, responsive design, image preview, and client-side interactions. |
| OpenAI Codex | Implemented and refined the features described in the prompt log below. |
| Firebase Authentication | Email and password account creation and sign-in. |
| Firebase Hosting and Firebase CLI | Website hosting and deployment. |
| Unsplash image CDN | Provides wallpaper photography from the curated ID list in `wallpapers.js`. |
| Google Fonts and system fonts | Lora, Caveat, and DM Sans are used for quote treatments; system font stacks provide fallbacks. |
| Browser `localStorage` | Stores each signed-in user's saved and recently removed quotes in that browser. |
| Python `http.server` | Serves the static site locally during development. |
| Craiyon and Adobe Photoshop | Generated and refined the branding graphic. |

The quote collection currently has 200 records. Of those, 168 have a direct `sourceUrl` in the data; the remaining entries do not have a direct source link in the app and should be checked before being reused elsewhere. Wallpaper IDs are deduplicated before the first 200 are exported. The wallpaper metadata documents Unsplash's license; see [Unsplash License](https://unsplash.com/license).

## AI and workflow integrations
- **Hugging Face Space:** Not used in the final site. A compatible Space or AI capability was considered, then removed from the requested scope. The built-in quote collection provides the needed functionality without a hosted inference service.
- **Ollama:** Not used. The user later requested its removal, so the final app does not make model requests.
- **n8n:** Not used.
- **Firebase Data Connect:** Configuration and example files are present in `dataconnect/`, but the browser app does not call Data Connect.

The quote experience uses the built-in `quotes.js` data rather than generating quotes with an online model. The Firebase Web App configuration is client-side configuration required for browser authentication; it is not a server credential. Saved quote data is local to the browser and is not synced between devices.

## Logo prompt
The Craiyon prompt used to generate the logo was:

> A wordless logo of a feather pen and inkpot using a warm brown palette from this website: https://final-term-project-ed2da.firebaseapp.com/

The generated image was refined in Adobe Photoshop to fit the site's palette. [Original Craiyon image](https://www.craiyon.com/en/image/b6RZseLQQoKnSkiM-HsEvA).

## Important Codex prompts and results
These selected prompts show the major stages of development. The result below each prompt summarizes what Codex implemented or helped refine.

### 1. Product concept and account flow
- **Prompt:** “Create an inspirational quote image generator that pairs a thematically fitting wallpaper with a famous quote and allows you to create an account to save your favourites for later viewing or downloads.”
  **Result:** Built the quote-image generator concept around themed quotes, photography, accounts, saved items, and downloads.
- **Prompt:** “Have user account creation and login occur on separate page before redirecting back to main page.”
  **Result:** Added a dedicated `signin/` page that supports account creation and sign-in, then returns users to the generator or collection.
- **Prompt:** “Create a new page to view all saved quote images & add the option to download them.”
  **Result:** Added the `saved/` collection page with quote-image cards and download actions.

### 2. Image customization and preview
- **Prompt:** “Add option for users to decide the dimensions & resolution of the image alongside the quote theme.”
  **Result:** Added controls for theme, dimensions, and output resolution, and used the selections when creating downloads.
- **Prompt:** “Include live image preview as user selects quote theme, dimensions & resolution.”
  **Result:** Connected the preview to completed customization choices and display settings before image creation.
- **Prompt:** “Modify JavaScript so that the accompanying background image for the quote does not update unless user manually refreshes the page or clicks the change background button.”
  **Result:** Kept the selected wallpaper stable while changing other options; the background changes only on explicit request or a page reload.
- **Prompt:** “Add option to change quote font & colour to improve visual contrast.”
  **Result:** Added script, serif, and sans-serif quote treatments with text-color choices and contrasting quote panels.

### 3. Accessibility, responsive design, and visual identity
- **Prompt:** “Adjust site so that it's responsive on both desktop and mobile.”
  **Result:** Added responsive layouts for page navigation, headers, controls, quote previews, and collection cards.
- **Prompts:** “Modify styling so that it has a dark yet warm vintage aesthetic,” “Adjust colour styling so that it passes contrast checker test and is legible,” and “Update font to old-fashioned serif font that remains legible.”
  **Result:** Built the warm dark palette, readable typography, contrast-aware buttons and text, and responsive type sizes. Later palette prompts replaced the remaining olive and green tones with existing browns.
- **Prompt:** “Replace `--sans` with typewriter style font family that's accessible across all OS & devices.”
  **Result:** Set the shared sans variable to a Courier/Liberation Mono stack with the generic `monospace` fallback.
- **Prompts:** “Use Inspo_Quote_Logo.png for branding graphic across all pages,” followed by “use Inspo_Quote_Logo.png to create favicon” and “update favicon so that it's circular.”
  **Result:** Added the logo to page headers and created a circular multi-size ICO favicon linked from all pages.

### 4. Quotes and wallpaper curation
- **Prompts:** “Increase built-in quotes from 35 to 200 verified inspirational quotes” and “Review inspirational quotes so that they are accurate and attributed to the right people.”
  **Result:** Expanded the local quote collection to 200 records and kept source metadata alongside sourced entries. A direct source link is present for 168 records; the other records remain a citation-review limitation.
- **Prompt:** “Move quotes from main.js to extra-quotes.js & rename it to `quotes.js`.”
  **Result:** Separated quote data into `quotes.js` and imported it into the generator logic.
- **Prompts:** “Expand the pool of possible wallpapers and verify that they are free-to-use,” “Review wallpaper pool so that it excludes people and only consists of landscape, nature, architecture, building & space photography,” and “Increase image wallpaper pool from 21 to 200 unique images.”
  **Result:** Moved wallpaper metadata into `wallpapers.js`, removed duplicates, and limited the exported pool to 200 IDs across the requested subject categories. The source images are delivered through Unsplash's CDN.

### 5. Collection, polish, and deployment
- **Prompt:** “Give users the option to remove or recover saved quotes from their collection.”
  **Result:** Added a Recently Removed section with restore actions. Removed quotes expire after 30 days.
- **Prompt:** “Replace full email address with circular profile placeholder & add design UX/UI elements that make it easy to tell when someone is signed in to the site.”
  **Result:** Replaced visible email addresses with a profile icon, status dot, and signed-in indicator.
- **Prompt:** “Put each site page into their own dedicated folders to keep files organized.”
  **Result:** Organized the pages and their scripts into `create/`, `saved/`, and `signin/`, updated navigation paths, and configured Firebase Hosting to redirect `/` to `/create/`.
- **Prompt:** “Update Firebase deployment to reflect the latest changes.”
  **Result:** Deployed the site to Firebase Hosting when requested. Firebase CLI recreates a local `.firebase` cache during deployment; the local cache and debug logs were consolidated under `logs/` afterward.

### 6. AI integration decision
- **Prompts:** “Add a Hugging Face Space or Hugging Face AI that matches this project & is compatible with Ollama,” followed later by “Remove Hugging Face & Ollama.”
  **Result:** No Hugging Face Space or Ollama connection remains in the final app. The static built-in quote pool supplies the quote choices without a model service.

## Problems encountered and solutions
- **ES modules and Firebase don't work reliably from `file://` URLs.** Serve the project over HTTP using the local instructions below.
- **Moving each page into its own folder changed its asset and navigation paths.** Updated the relative links and added a Firebase Hosting redirect from `/` to `/create/`.
- **The wallpaper should stay stable while other settings change.** Kept background selection separate from preview customization and added an explicit background-change action.
- **Browsers can cache favicons aggressively.** Created a circular multi-resolution `.ico` and added a version query to the icon links.
- **Saved quotes are stored in `localStorage`, not a cloud database.** Firebase sign-in identifies the local collection, but saved items do not sync across browsers or devices. Removed items expire on the next collection load or while the collection page remains open.
- **Not every quote has a direct citation link in the app.** The data contains 200 records; 168 currently have `sourceUrl` links. Review the rest before citing them outside the project.
- **Firebase CLI recreates `.firebase/` during deployment.** The current cache was moved into `logs/` after deployment; the CLI may recreate the root cache directory the next time it runs.

## Run locally
This is a static site that uses JavaScript ES modules. From the project root, start a local HTTP server:

```sh
python3 -m http.server 8000
```

Open <http://localhost:8000/create/>. Firebase Hosting redirects the domain root to `/create/` after deployment. Firebase Authentication also requires the local development domain to be authorized in the Firebase project's Authentication settings.

## Deploy to Firebase Hosting
Install and authenticate the Firebase CLI:

```sh
npm install -g firebase-tools
firebase login
```

From the project root, deploy Hosting:

```sh
firebase deploy --only hosting --project final-term-project-ed2da
```

## Project files
- `create/` — quote generator page (`index.html`) and behavior (`main.js`).
- `saved/` — collection page (`index.html`) and behavior (`saved.js`).
- `signin/` — account page (`index.html`) and behavior (`signin.js`).
- `quotes.js` — built-in quote records and source metadata.
- `wallpapers.js` — curated wallpaper metadata.
- `Inspo_Quote_Logo.png`, `favicon.ico` — branding and browser icon.
- `style.css` — shared responsive styles.
- `firebase.json`, `.firebaserc` — Firebase Hosting and project configuration.
- `logs/` — local debug logs and consolidated Firebase files; ignored by Git and Firebase Hosting.
- `dataconnect/` — Data Connect scaffold and examples; not used by the current browser app.
