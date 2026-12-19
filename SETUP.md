# Feather Studio: setup

## Use it as a website
Feather Studio is a plain static website. Host the files below on any static host and it works on phones, tablets and computers.
Open index.html straight from a folder to try it. Without Firebase keys nothing is counted and there is no sign-in.
Installing to the home screen and offline use need the files to be hosted (HTTPS).

## 1. Publish on GitHub Pages (free)
1. Create a public repository and upload all these files to its top level.
2. Settings > Pages > Deploy from a branch > main, / (root).
3. Note your address, e.g. https://yourname.github.io/feather-studio/
4. Open it on any device. Use the browser menu > Install app / Add to Home Screen to get an app icon.
5. Own domain (optional): Settings > Pages > Custom domain, then add the same domain to Firebase authorized domains.

## 2. Create Firebase (free Spark plan)
1. console.firebase.google.com > create a project.
2. Add a Web app. Copy apiKey, authDomain, projectId and appId into config.js.
3. Authentication > Sign-in method > enable Google.
4. Authentication > Settings > Authorized domains > add yourname.github.io
5. Firestore Database > create (production mode).
6. Firestore > Rules > paste firestore.rules > Publish.
7. Upload the edited config.js to GitHub.

## 3. Make yourself admin
1. Open .../admin.html and sign in. It shows your user ID.
2. In the Firestore rules, replace PASTE_YOUR_ADMIN_UID with that ID. Publish.
3. Sign in on admin.html again to see the numbers.

## Notes
- The Firebase web apiKey is meant to be public. The rules protect the data.
- "Active" means a user checked in. Offline use is not measured.
- The weekly lock runs on the user's device, so a skilled user can bypass it.
- Open the page in Chrome, not inside the Facebook or Messenger browser (Google sign-in may fail there).
- After changing files, users get the update the next time they open the app online.


## 4. Turn on Google Drive and OneDrive (optional, free)
Visitors sign in with their own account. Their files stay in their own drive; you never see them.
Use your published https address (e.g. https://yourname.github.io/feather-studio/) in every step. Sign-in does not work from file:// or inside the Claude preview.

### Google Drive
1. console.cloud.google.com > create a project > APIs & Services > Library > enable "Google Drive API" (and "Google Picker API" if you want "Pick from Google Drive").
2. OAuth consent screen > External > fill the app name and your email > add the scope .../auth/drive.file (it is not a sensitive scope, so no review is needed) > Publish app.
3. Credentials > Create credentials > OAuth client ID > Web application > Authorized JavaScript origins: https://yourname.github.io (no path) > Create.
4. Copy the Client ID into config.js: drive.google.clientId.
5. Optional (Picker): Credentials > Create credentials > API key (restrict it to your website and the Picker API) > put it in drive.google.apiKey. Put your project number in drive.google.appId.

### OneDrive
1. portal.azure.com > Microsoft Entra ID > App registrations > New registration.
2. Supported account types: "Accounts in any organizational directory and personal Microsoft accounts".
3. Redirect URI: platform "Single-page application (SPA)", value = your exact page address, e.g. https://yourname.github.io/feather-studio/ (with the trailing slash, or the exact file name if you use one).
4. API permissions > Microsoft Graph > Delegated: Files.ReadWrite, User.Read, offline_access.
5. Copy the Application (client) ID into config.js: drive.microsoft.clientId.

Upload the edited config.js. Users then see Connect buttons on the Drive page. Terabox is not supported because it has no public sign-in API for websites.

## 5. Fonts, photos, icons (v41)

- **Fonts:** Text tool, "More fonts..." opens about 150 Google Fonts (including Bangla). They load from Google Fonts, so the user needs internet. Saved designs reload their fonts automatically.
- **Photos / Icons / Stickers / AI image:** Elements, first four tabs. No setup needed.
  - Photos use Openverse (CC0 / public domain by default; a checkbox adds CC BY photos and the credit line is added to the design).
  - Icons and stickers use the Iconify API.
  - AI image uses Pollinations (free, unofficial, can be slow or busy).
  - Optional: put a free Pixabay key in `config.js` under `media.pixabay` to add Pixabay photos.
- These all need internet and are not tested against the live services from the build sandbox (only with simulated replies), so check them once after you publish.

## 6. Uploads (v56)

- Elements, **Uploads** tab: upload pictures, SVG and fonts (.ttf, .otf, .woff, .woff2). They are kept on the user's own device (browser storage) and can be reused in any design. Nothing is uploaded to a server.
- Drag files onto the page or paste a copied picture (Ctrl+V) while editing a design.
- Home page, **Open a file**: opens an image as a new design, a Word / text file in Documents, Excel / CSV in Spreadsheets, PowerPoint in Presentations.
- PDF files are not supported yet.

## 7. Opening PDF files (v57)
Drop a PDF anywhere, or use "Open a file" on the home screen. Each page (up to 30) becomes a page of a new Design, shown as a picture, so you can add text, shapes and stamps on top. The PDF reader is built into index.html, so it needs no internet.

## 8. Photos in place (v58)
In Design, tap an empty photo frame (CV, ID card, poster) and your phone or computer picker opens right there; the photo fills the frame. In Documents, tap a template's sample picture to replace it. No need to go back to the home screen.

## 9. Bigger bottom tabs (v59)
Text (86 styles, combos, badges), Shapes (60+ shapes and lines), Manga (16 page layouts, bubbles, effects, tones, sound effects), Image (frames, 20 filters, crop and style), Draw (11 brushes, colours) and Page (colours, gradients, patterns, photo background) now open as full panels with categories. Google fonts used by some styles load when online.

## 10. Merged additions (v61)
Photo editor: Effects, Frames, Text, Stickers, Draw and Backdrop tabs. Design: the purple "Pro" button (precise edit, page, cover, poster and style kits). Both came from your edited file and are now part of the main build.

## 11. Themes and cover details (v66)
Merged from your v65 file: the 15 colour themes (Themes button in the home header, saved on the device; default is Hunter System) and the cover-details features in the Pro panel.

## 12. v67 fixes
- Text, Shapes, Manga, Image, Draw and Page panels are now readable on every colour theme (labels were dark grey on dark themes; the selected tab chip was white on yellow/light accents).
- The small "NEW" badge in the sidebar is darker for readability.

## 13. v68 Manga section
Bottom bar, Manga tab now has ten sections: Pages (12 full ready-made colourful pages with live previews), Panels (28 layouts incl. slanted ones; "Panels take photos" lets you tap a panel to put your picture in it), Bubbles (24, arrive with editable text; lettering fonts Hand/Comic/Clean/Bangla), Emotes (24), Effects (31), Tones (12, in palette colours), SFX (38 incl. Bangla, four styles), Colour (12 palettes; tap a colour to recolour the selected object), Backgrounds (16) and Tools (border, corner, shadow, numbers).
The chosen palette recolours the page templates, emotes, effects, SFX and backgrounds.

## 14. v69
- Seven themes that showed other people's characters now use original artwork and new names: Ocean Voyage, Crimson Dusk, Iron Watch, Moonlit Roof, Aurora, Daybreak, Trailblazer (ids unchanged, so saved choices still work). They share one set of section icons, which also made the page about 0.6 MB smaller.
- Design editor: select a picture, Image tab, Add, "Remove background" (works offline; use the Photo editor Cut-out tab to touch up).
- "Fill empty photo frames" now falls back to built-in pictures when there is no internet.
- Home header fits 320px-wide phones.

## 15. What is new in v70

- **Remove background**: after the automatic cut-out, a refine screen lets you erase or restore with a soft brush (Undo, brush size).
- **Fill with photos bar**: opening a poster, social, story, menu etc. template with empty photo frames offers a topic box and fills them in one tap (built-in pictures when offline).
- **Manga**: 16 posable mannequin figures (Poses tab), Webtoon long-scroll strips (bottom of Panels tab), and Reshape panel (Tools tab) to drag a panel's corners.
- **GIF export**: Animate panel, Export GIF (small, loops, up to 480 px).
- **Photo editor**: Clone stamp brush (tap to set the source, then paint) and Colour pop (keep one colour, the rest black and white). Spot fix already existed.
- **Ledger**: Radar chart. **Stage**: transitions Up, Circle and Blur.
- Publish the whole FeatherStudio folder (the zip), not only index.html.

## 16. What is new in v71 (Office-style Quill, Ledger, Stage)

- **Office look**: flat full-width ribbon, coloured title bar and tabs (Word blue, Excel green, PowerPoint orange), coloured status bar, square menus and dialogs, a "File" button, and Save / Undo / Redo in the title bar.
- **Ribbon collapse**: when the window is narrow, groups fold into drop-down buttons (like Office) instead of being cut off.
- **Quill**: Paste button (Home), Undo/Redo moved to the title bar so Styles and Editing fit.
- **Stage**: labelled Shape fill / Shape outline buttons.
- **Bug fix (Ledger)**: Undo now reverses formatting (bold, fill, number format), not only typing.
- Tested here: .xlsx and .pptx export then re-open, shortcuts, right-click menu, Find. Not verified: opening files made by real Microsoft Office with complex content (charts, macros, SmartArt).

## 17. v72: new app names

The three apps are now **Quill** (documents), **Ledger** (spreadsheets) and **Stage** (presentations). Earlier sections of this file were renamed to match. Files you saved before still open; only the visible names changed.

## 18. v73: Pro layer

- **Ctrl+K command palette** (also Alt+Q, or the "Tell me what you want to do" button) in Ledger and Stage; Quill and the home screen keep their existing palette.
- **Shortcuts sheet**: press `?` (when not typing) or Ctrl+/ in any app.
- **Polish**: soft pop-in for menus and dialogs, clear keyboard focus rings, reduced-motion support.
- **Accessibility**: icon-only buttons get screen-reader labels; ribbons are marked as toolbars.

## 19. v74: Office depth, new startup, fixes
- Stage: new Review tab (spelling, word count, comments, accessibility check, alt text, language); Design colour schemes, font pairs, quick backgrounds; Insert quick text styles, date and time, symbols, equations, video/audio links; Slide Show loop and auto-advance; 9 more animation effects.
- Ledger: Page Layout (margins, orientation, size, scaling, print titles, gridlines, headings, header and footer); Review (spelling, error check, all notes, language); Formulas error checking; View (zoom to selection, full screen).
- All three apps: font catalogue of about 150 fonts; ribbons scroll sideways on phones.
- Design editor: smart guides, Layout, Brand switch and Share tools.
- New startup splash that shows before the dashboard; theme colour swatches stay visible; side menu opens template start screens.
- Remember to publish the whole FeatherStudio folder, not only index.html.

## 20. v75: more templates
- Manga page templates: 8 new (Rival face-off, School life, Mystery, Romance, Sports match, Fantasy, Vertical strip, Title page).
- Manga panel pages: 8 new (Rival clash, Rainy day, Ninja night, Cooking battle, Space voyage, Festival, Study panic, Hero entrance).
- 8 new Story, 7 new Square post and 8 new Poster templates, including Bangla ones (Eid, Victory Day).
- Publish the whole FeatherStudio folder, not only index.html.

## 21. v76: office templates
- Stage: 10 new full 10-slide decks under "More styles" (Chalk lesson, Thesis defence, Startup, Finance report, Health, Creative, Minimal, Nature, Tech night, Kids).
- Ledger: 8 new workbook templates (CGPA calculator, Habit tracker, Event planner, Profit and loss, Quiz marks, Shopping list, Quotation, Result summary) plus a Student timetable.
- Publish the whole FeatherStudio folder, not only index.html.

## 22. v77: Quick Look and version history
- Quick Look: hover or focus a project card and press Space (or long-press on a phone) for a large preview with Open and Close.
- Version history (Design editor, Studio panel, "Versions"): save named versions, automatic version every 5 minutes while editing, restore any version. Stored on this device only.
- Publish the whole FeatherStudio folder, not only index.html.

## 23. v78: speed
- The page now paints its first screen about 3x sooner: heavy CSS (fonts and theme artwork) moved out of the blocking head.
- Theme artwork loads only for the theme in use; the PDF library loads only when you export a PDF.
- Canvas pixel density capped at 2x so phones with very sharp screens draw faster.
- Publish the whole FeatherStudio folder, not only index.html.

## 24. v79: tidier sidebar, new startup
- Sidebar regrouped into Create, Office, Library plus a compact account and backup area; the 18 template sections now live only on the Templates page; clean line icons.
- New minimal startup screen (logo, name, thin progress line), shorter at about 2 seconds.
- Publish the whole FeatherStudio folder, not only index.html.

## 25. v80 – Ribbon galleries in all three Office apps
Every dropdown in the ribbons now opens a visual gallery with live previews instead of a short text list.
- **Ledger:** Cell styles (59 tiles, grouped), Format as table (31 styles: Light/Medium/Dark × 10 colours), Borders (12), Office-style colour palettes (theme colours with tints, standard colours, recent colours) for fill and font colour, 12 chart types with previews, 31 number formats, 17 currencies, 28 font sizes, 12 paper sizes.
- **Stage:** 24 themes (light and dark), 29 transitions with previews, 50+ animations in Entrance / Emphasis / Exit groups (exit effects hide the object when played), 50+ shapes in categories, visual slide-layout gallery, shape quick styles, 10 slide sizes.
- **Quill:** All-styles gallery (34 styles incl. callouts, notes, pull quotes), 31 bullet styles, 14 numbering styles (incl. Bangla digits), 23 text effects, 10 line spacings, 35 table styles, colour palettes for font colour, highlight, shading and cell shading.
Publish the whole FeatherStudio folder, not only index.html.

## 26. v81 – WordArt gallery and AutoSum
- Stage: WordArt is now a visual gallery of 24 text effects (gradients, neon colours, glass, marker, long shadow…).
- Ledger: AutoSum (Home and Formulas) now offers Sum, Average, Count numbers, Count non-empty, Max, Min, Median, Product and Std deviation.

## 27. v82 – Stage bullet/numbering galleries, more Quill paper sizes
- Stage: Bullets gallery (18 styles) and Numbering gallery (12 styles, incl. Bangla digits, roman, alpha, 01.).
- Quill: 10 more paper sizes (A6, A2, B4, B6, Folio, Statement, Ledger, Postcard, Square, Envelope C4).

## 28. v83 – Connect your own drive, no config needed
On the Drive page, if no client ID is in config.js, each provider shows a **Set up** button. It opens a screen with the exact redirect address, short steps for Google and Microsoft, and two boxes for the client IDs. They are saved on that device only (localStorage `fs.myIds`). Your files stay in your own Google Drive or OneDrive. An ID in config.js still works and is used by default for all visitors. Drive is opened from the cloud button at the top.
Note: Google and Microsoft always require one app registration per website address; this cannot be skipped. Registering once in config.js is the easiest path for your visitors.

## 29. v85 – Blank option first in every template section
Each section on the Templates page (Photo frames, Square post, Story, Poster, Presentation, Manga page, CV…) now starts with a "Blank …" card that opens an empty white canvas in that section's size.

## 30. v86 – Themes, Save/Open choices, Quill fixes
- **Default theme is now Classic (light).** The old dark artwork themes were removed except "Hunter System". New clean themes: Ocean, Forest, Rose, Lilac, Sand, Slate (change from the 🎨 button). Theme choice is stored under `fs.skin2`, so everyone starts on Classic once.
- **Drive button removed from the editors' top bars.** Instead, **Save as…** (Quill: File tab; Ledger/Stage: File menu and Share menu) asks: This device, or Google Drive / OneDrive (if connected). **Open** asks: This device, or browse your drive (folders and matching files only).
- **Quill:** overlapping ribbon labels fixed (page-setup row now wraps cleanly, group labels no longer clip). Font size now has a ▾ button and opens a size list like Ledger/Stage.

## 31. v87 – Themes redesigned (futuristic) and faster switching
- Restored all the artwork themes and replaced the plain ones with six new, sharp-edged futuristic themes drawn in code (no photos, so they stay light): **Neon Grid, Blood Circuit, Toxic Core, Plasma Rift, Titanium, Solar Flare** – each with its own hero art, app icons, emblem and slogan. Classic stays the default.
- Theme switching: the theme's styles are loaded first and applied in one step (no flash), the style pack is pre-decoded when the picker opens and the chosen theme is pre-loaded when you hover or focus it (about 0.13 s to switch in testing). The choice is saved and applied before first paint.
- The mascot box at the bottom of the sidebar no longer overlaps Settings on shorter screens.

## 32. v88 – Phone scrolling no longer opens things by accident
A small tap guard runs in the main app and inside Quill, Ledger and Stage. A tap is ignored if the finger moved more than a few pixels, or if the page or a list was still scrolling when the finger lifted. Real taps still work normally.

## 33. v89 – new animated banners and dashboard motion
- The dashboard banner in all 20 artwork themes was redrawn as abstract action art (blade bursts, claw slashes, crossed sabres, storm lightning, shattered glass, petal vortex, phoenix blades, radiation core, plasma vortex and more). Each theme has its own composition.
- The banners are animated SVG (spinning blades, flashing slashes, sparks, lightning, camera shake). They stop moving automatically if the device has "reduce motion" turned on.
- The dashboard also animates: the banner fades in with a glowing border and light sweep, and the cards slide in one after another.
- Theme picker thumbnails were updated to match. Aurora's welcome text now reads "ARISE".

## 34. v90 – 11 illustrated "Art" themes
- Added 11 themes built from your mockups, marked "· Art" in the theme picker: Iron Forge, Sakura Studio, Flame Slayer, Jade Monarch, Survey Scout, Cursed Energy, Hunter System, Red Monarch, Violet Rift, Golden Dawn and Ember Storm. They sit right after Classic.
- The dashboard banner uses the illustrated artwork and is animated: a slow camera drift, plus a live effects layer (embers, falling petals, rain and lightning, ash, golden sparkles) in the theme's colours. The effects stop if the device has "reduce motion" on.
- Each Art theme reuses the colours and icons of an existing theme and only swaps the banner artwork, so the file grew by about 1 MB.

## 35. v91 – Art themes fix
- Fixed: choosing one of the "· Art" themes showed a black screen when the browser blocks saved settings (as in the Claude app preview). The theme now applies correctly in that case too.

## 36. v92 – Scrolling no longer opens editors on the home screen
- Fixed the real cause: the Document / Spreadsheet / Presentation / Photo cards on the home screen opened as soon as a finger was lifted over them, even after a scroll. They now open only on a real tap (short, no finger movement, page not scrolled). Includes the v91 Art theme black-screen fix.

## 37. v93 – Home cards open only on a real tap
- The home-screen cards no longer have any lift-the-finger shortcut; they open through the normal tap only, which the browser cancels whenever you scroll.

## 38. v94 – Classic + System as the default
- New visitors now start on the Classic theme with Appearance set to System, so the site follows the phone's light or dark mode. Anyone who already chose Light or Dark in Settings keeps their choice.

## 39. v95 – Backup and restore feedback
- Settings > Your data: "Download backup" now opens a panel that says how many items it contains, then offers Download, Share (save to Drive or Files) and Copy as text. If a browser or preview blocks downloads, the Share and Copy options still work.
- "Choose file" now opens a panel where you can pick a backup file or paste the backup text to restore it.

## 40. v96: your edits merged
- Quill: ribbon groups with several big buttons now sit side by side (no vertical scroll), and updateState/stats are throttled so typing stays fast.
- Leaving a design, photo, document, spreadsheet or presentation asks "Save changes?" (Cancel / Don't save / Save). The home page is hidden while an Office app is open.
- Universities: Naogaon University added (173). 53 official logos are built in (resized to 256px, about 0.85MB). No default university: new assignment covers use your chosen one, or ask you to pick a logo. "Use for all my assignments" button added. "Submitted to/by" university lines are filled in.

## 41. v97: debug and optimise pass
- Checked: 1,812 template builds (19 sections x 3 colour modes), random clicks through every design tool, all 32 themes, Quill/Ledger/Stage and memory use when opening and closing designs. No script errors.
- Fixed: four posters (Mind map notes, Christmas market, Sweet stripes, All about me doodle) held a thin invisible shape outside the page. New designs now drop shapes that sit fully off the page.
- Startup measured: about 0.4s of CPU on a throttled phone; deferring fonts and payloads gained under 15% so it was not kept.

## 42. Sign-in with Google and Facebook, and cloud backup (v98)
Everything below is free on the Firebase Spark plan. Do not upgrade to Blaze.

1. Firebase console, your project, **Build, Authentication, Get started, Sign-in method**.
2. **Google**: switch on, pick a support email, Save.
3. **Facebook**:
   - Go to developers.facebook.com, My Apps, Create App (type Consumer, or Authenticate and request data).
   - Add the **Facebook Login** product. Copy the app's **App ID** and **App Secret** into Firebase (Authentication, Sign-in method, Facebook), Save.
   - Firebase shows an **OAuth redirect URI**. Paste it into Facebook Login, Settings, **Valid OAuth Redirect URIs**.
   - In the Facebook app, Settings, Basic: add your **Privacy Policy URL** and a contact email, then switch the app from Development to **Live** (top of the page). Name and email need no extra review.
4. **Authentication, Settings, Authorized domains**: add your site address (for example `yourname.pages.dev`, `yourname.github.io`). `localhost` and your `firebaseapp.com` address are already there.
5. Paste the web app keys (Project settings, Your apps, Web) into `config.js`.
6. **Firestore Database**: create it (production mode), then open Rules and paste `firestore.rules`. Replace `PASTE_YOUR_ADMIN_UID` with your own user id (shown on admin.html after you sign in).
7. Publish the whole folder.

What users get: Settings shows an **Account and cloud backup** card. They can sign in, back up everything as one compressed copy (up to 12 MB each), restore it on another device, or delete it. Restoring adds items next to what is already on the device, so nothing is overwritten. Your free Firestore space is 1 GB in total, shared by everybody, so the 12 MB cap matters: it is checked in the app and in the rules.

Privacy policy for Facebook: the app's own text is under Settings, Privacy (What we collect). Copy it into a public page (a GitHub Pages page or a Google Doc shared as "anyone with the link") and paste that link as the Privacy Policy URL in Facebook.

## 43. v99: sign-in page for first visit only
- A first-time visitor sees a full-page "Sign in or sign up" with Continue with Google and Continue with Facebook. The same button creates the account the first time and signs in after that.
- After that the page never shows again on that device, even offline. The 7-day check-in requirement is gone (activity is still counted quietly when online).
- It shows again only if the person signs out (Settings, Account card, or the Account dialog), or Firebase reports that their session no longer exists.
- Until the Firebase keys are in config.js the page stays hidden (demo mode).
