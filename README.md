# Faisal Faiz: personal brand website

A fast, static website. All text, numbers, images and videos are listed in **one file: `content.js`**.
You never need to touch `index.html` to update the site.

## Folder

```
index.html        the website (design + logic)
content.js        everything the site says and shows (edit this)
assets/img/       images (hero, portrait, creatives, video covers)
assets/video/     compressed MP4 videos
```

## Put it online (free, about 5 minutes)

**Option A: Netlify Drop (easiest)**
1. Go to app.netlify.com/drop and sign in.
2. Drag the whole website folder onto the page.
3. You get a live link. Under *Domain settings* you can rename it (e.g. faisalfaiz.netlify.app) or connect your own domain.
4. To update later: open the site in Netlify, go to *Deploys*, and drag the folder in again.

**Option B: GitHub Pages**
1. Create a public repository, upload every file and folder.
2. Settings → Pages → Deploy from branch → `main` / root.

## Update the content yourself

1. Open your live site and press **Shift + E** (or click **Edit site** in the footer, or add `#studio` to the end of the address).
2. Pick a section from the dropdown and edit. The page updates as you type and your edits are kept in this browser.
   - **+ Add** creates a new item (project, video, job, stat…); ↑ ↓ reorder; ✕ removes.
   - **Upload** next to any image swaps it. The image is embedded in content.js automatically.
   - Turn off **Show this section** to hide a whole section.
3. Click **Export content.js**. A new `content.js` downloads.
4. Replace the old `content.js` in your folder with it and re-upload the folder (step 4 of Option A).

Visitors never see your unsaved edits: they only see what is in the uploaded `content.js`.

### Adding a new video
Videos are too large to embed, so:
1. Put the MP4 in `assets/video/` (keep it under ~5 MB; 720p is plenty).
2. In the Edit Studio → Videos → **+ Add**, set `src` to `assets/video/yourfile.mp4` and upload a cover image as the poster.
3. Set `format` to `vertical` (reels) or `landscape` (films). `group` becomes a filter button.

## LinkedIn & freelancing

- **LinkedIn**: Profile → *Add section* → *Featured* → *Add a link* → paste your site URL. Also add it under *Contact info → Website* (choose "Portfolio").
- The site has a share preview image (`assets/img/og.jpg`), so links look good on LinkedIn, WhatsApp and Messenger.
- **Fiverr / Upwork / proposals**: link straight to sections, e.g. `yoursite.com/#work`, `#videos`, `#services`, `#contact`.
- The contact form opens the visitor's email app with a pre-filled enquiry to your address.
