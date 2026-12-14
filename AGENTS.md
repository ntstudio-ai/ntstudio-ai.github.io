# AGENTS.md

Marketing site for NT Studio's Android apps, plus each app's privacy policy and terms. The only app so far is Ultimate Clicker (`nt.studio.ultimateclicker` on Google Play); more will be added. Static HTML/CSS/JS with no build step, package manager, tests, or linter.

It is adapted from the WebThemez "alive" coming-soon template, so much of the CSS and JS targets elements that are not on the home page.

## Deployment

GitHub Pages serves `master` at https://ntstudio-ai.github.io/. **A push to `master` is a production deploy.**

- `index.html` has no Jekyll front matter, so it is served as is. The `jekyll-theme-cayman` theme in `_config.yml` does not affect it.
- Every committed file is potentially public, including this one. Don't commit drafts, notes, or secrets.
- `app-ads.txt` is the AdMob seller declaration for the app. It must stay at the repo root with its content unchanged unless a change is explicitly requested.

## Preview and verify

```
python -m http.server 8000
```

Open http://localhost:8000/ and check:

- The browser console has no errors.
- The banner slideshow rotates.
- The app tile in the dark `#services` section fades in.
- The layout holds at 768px and 480px, the main CSS breakpoints.

Local HTTP does not reveal mixed-content problems. Check the console on the live HTTPS site after deploying.

## Where things are

| Path | Purpose |
| --- | --- |
| `index.html` | Home page content |
| `<app-slug>/privacy-policy/index.html` | One privacy policy per app, e.g. `ultimate-clicker/` |
| `<app-slug>/terms/index.html` | One terms of use page per app |
| `css/styles.css` | Home page styles |
| `css/policy.css` | Styles shared by all policy and terms pages, which don't load `styles.css` or any JS |
| `js/custom.js` | Home page behavior: slideshow, scroll reveal, back to top; the only script to edit |
| `images/` | Images, including unused ones |
| `font/` | Font Awesome 4.2.0; the page loads `font/css/font-awesome.min.css` |
| other `css/`, `js/` files | Third-party libraries; don't edit |

Home page sections, in order: `#home` (banner), `#services` (app tiles), `#ultimateClickerIntro` (description, screenshots, features, requirements), `.copyright`.

## Common edits

- **Play Store link:** it appears twice in `index.html`, in the banner and at the end of the features column. Update both.
- **Banner photos:** the list is in `js/custom.js` (`$.backstretch([...])`), not in the HTML or CSS.
- **New app:** add a `.col-md-3` tile in `#services` that links to a new `<section class="appIntro">` with its own id. Add its policy and terms pages as described below, and link to them from the section.
- **New section:** give it an opaque background (`.colord` is dark, `.appIntro` is white). The slideshow is fixed behind the whole page and shows through transparent sections.
- **Accent color:** `#FF5200`, hardcoded throughout `styles.css`.
- **New images:** resize and compress first. Existing screenshots are about 1690x3000 and 1.5-4.4 MB but display at 130px wide, and the banner photos are 1.4-1.9 MB each.

## Privacy policies and terms

Each app has `/<app-slug>/privacy-policy/` and `/<app-slug>/terms/`, with a lowercase, hyphenated slug. The policies are hosted only here, not on privacypolicies.com.

`ultimate-clicker/private-policy/` is only a redirect to `privacy-policy/`. Don't create one for new apps.

- For a new app, copy both `ultimate-clicker/` pages, then replace the app name, logo, title, description, and text. Don't assume one app's data practices apply to another.
- Every statement must match the app. Before changing a policy, check the app's source (a separate repository): the merged release manifest's permissions, the SDKs in `app/build.gradle`, and what is sent to Analytics and Crashlytics. An SDK or permission change in the app usually means a policy change here.
- The Ultimate Clicker policy was written from version 1.6.3 (AdMob, Firebase Analytics, Crashlytics, In-App Messaging). It must agree with the Data safety form in Play Console.
- These are legal texts. Don't reword them unless asked. When one changes, update its "Last updated" date.
- Don't rename or move a published policy without leaving a redirect. Store listings and installed apps may link to it.

## Gotchas

- **Keep jQuery at 1.8.2** unless you also rewrite its callers. `custom.js` uses `.toggle(fn, fn)`, removed in 1.9, and `waypoints.js` uses `.load(fn)`, removed in 3.0. Bootstrap is 3.0.0 (the template comment says 3.2.0), so use v3 class names.
- **The countdown plugin looks unused but is load-bearing.** `custom.js` calls `.countdown()` unconditionally. Removing only the `jquery.countdown.js` script tag throws an error that also stops the slideshow and scroll reveal. Remove the countdown block at the top of `custom.js` at the same time.
- **`#services .col-md-3` is hidden by JS** (inline `opacity: 0`) and only becomes visible through the `fadeInUp` animation in `animate.css`. If tiles disappear, check the waypoint code and that stylesheet.
- **`.row .six` sets the two-column width** in `.appIntro` (50%, then auto at 768px and below). It overrides the `col-md-3` class on the same element.
- **`p` margins use `!important`** in `styles.css`, so overrides need it too.
- **Font Awesome loads twice:** local 4.2.0, then 4.7.0 from cdnjs, which wins. Use v4 icon names (`fa fa-...`).
- `css/font-awesome*.css` are unused duplicates with broken font paths. Use the copies in `font/css/`.

## Known issues

Don't fix these as a side effect of unrelated work.

- Open Sans and Raleway don't load in production. `styles.css` imports them over `http://`, which browsers block on the HTTPS site. Changing both `@import` URLs to `https://` fixes it, but then Google receives visitors' IP addresses, so also update "This website" in the privacy policy.
- `<meta name="description">` is empty, and the Play Store badge images have empty `alt` text.
- The footer year is hardcoded to 2021.
- Unused files: `css/isotope.css`, `css/font-awesome*.css`, `js/jquery.fittext.js`, and in `images/`: `img1.jpg`, `img2.jpg`, `img3.jpg`, `logo.png`, `picture-136.png`, `Showcase_Comprehensive_Gestures.png`, `Showcase_Unlimited_Configurations.png`.

## Conventions

- Match the surrounding style: 2-space indent in `index.html`, tabs in `styles.css`.
- Keep asset paths relative (`images/...`) and load external resources over `https://`.
- File names are case-sensitive on GitHub Pages but not on Windows or macOS. Match case exactly, e.g. `Showcase_Games.png`.
- Keep product claims (features, Android version, permissions) as written unless given new facts.
