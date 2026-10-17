# Troubleshooting

Problems you are likely to meet when running or changing this site, and how to fix them. The FAQ is at the [bottom](#faq).

---

## Install and run

### `npm install` or `npm run dev` fails right away

**Cause:** Node.js is too old. The site needs Node.js **22 or newer**: `package.json` sets `"engines": { "node": ">=22" }`. npm still does not stop the install on an older version: it prints an `EBADENGINE` warning and carries on (it refuses only when `engine-strict` is turned on).

**Fix:**

```bash
node -v
```

If the version is lower than 22, install a current LTS release (see [Installation](Installation#step-1-install-nodejs)), delete `node_modules`, and run `npm install` again.

### A Vercel deployment fails because of the Node.js version

**Cause:** Vercel stopped building with Node.js 20 on 2026-10-01, after Node.js 20 reached its end of life in April 2026. New deployments of a project whose **Node.js Version** setting is still 20.x fail.

**Fix:** make sure your copy has the current `package.json`, which sets `"engines": { "node": ">=22" }`. Vercel uses that field instead of the project setting. If your fork is older, update it from the original repository or add the field yourself. You can also set **Project Settings → Build and Deployment → Node.js Version** to 22.x or 24.x. Then redeploy.

### Port 3000 is already in use

**Cause:** another app (or another copy of this site) is using port 3000.

`npm run dev` handles this by itself: when no port is given, Next.js moves to the next free port and prints the new address (for example `http://localhost:3001`). `npm run start` does not: it stops with an `EADDRINUSE` error.

**Fix:** stop the other app, or choose a port yourself:

```bash
npm run dev -- -p 3001
npm run start -- -p 3001
```

### The build or dev server fails while fetching fonts

**Cause:** the fonts (Outfit, Inter, JetBrains Mono) are loaded with `next/font/google`, which downloads them from Google Fonts during `npm run dev` and `npm run build`. Without internet access, or behind a strict firewall or proxy, that download fails.

**Fix:** build on a machine with internet access, allow access to Google Fonts, or switch the fonts in `src/resources/once-ui.config.js` to `next/font/local` with font files you add to the project.

### `sharp` errors after copying the project to another machine

**Cause:** `sharp` installs a native build for the operating system and CPU it was installed on. Copying `node_modules` from macOS to Linux (or from Windows to a server) leaves the wrong build in place.

**Fix:** never copy `node_modules`. On the target machine:

```bash
rm -rf node_modules
npm install
```

On Windows PowerShell use `Remove-Item -Recurse -Force node_modules` instead of `rm -rf`.

### `npm run start` says there is no production build

**Cause:** `next start` serves the `.next` folder created by `next build`.

**Fix:** run `npm run build` first, then `npm run start`.

### `npm run lint` asks how to configure ESLint

**Cause:** the `lint` script runs `next lint`, but the repo ships no ESLint configuration or ESLint packages. Since Next.js 15.5, `next lint` also prints a deprecation notice, because the command is being retired in favor of running ESLint directly.

**Fix:** choose a setup when asked, or skip linting. It is not needed to build or run the site.

---

## Language and routing

### Every visit lands on the wrong language

**Cause:** the middleware checks the `locale` cookie first. Once you pick a language in the switcher, that choice is saved for one year and overrides your browser language.

**Fix:** pick the right language in the header, or delete the `locale` cookie for the site in your browser. Without the cookie, the browser's language list (`Accept-Language`) decides, and `en` is the fallback.

### A new file in public returns 404

**Cause:** the middleware redirects every path that does not start with a language, except paths starting with `_next`, `api`, `img`, `favicon.ico` and `manifest.json`. A new file such as `public/robots.txt` or `public/sitemap.xml` is redirected to `/en/robots.txt`, which does not exist.

**Fix:** put images in `public/img/`, or add the file name to the `matcher` in `src/middleware.js`:

```js
export const config = {
    matcher: ["/((?!_next|api|img|favicon.ico|manifest.json|robots.txt|sitemap.xml).*)"]
};
```

### I added a language but visitors never get it automatically

**Cause:** the middleware compares only the **first two letters** of each browser language. A code like `pt-BR` or `zh-TW` can never match.

**Fix:** use a two-letter code in `locales`. See [Internationalization](Internationalization#adding-a-language).

### The not-found page breaks for a newly added language

**Cause:** `src/app/[locale]/not-found.jsx` imports each dictionary by hand and keeps its own `{ en, tr, es, pt, fr, de, ru }` map. A new code is missing from it, so `dict` is `undefined`.

**Fix:** import the new JSON file in `not-found.jsx` and add it to the `dictionaries` object.

### An unknown address shows a plain 404 page without the site header

**Cause:** `src/app/[locale]/not-found.jsx` is only used when `notFound()` is called inside the `[locale]` segment. The code never calls it and has no catch-all route, so an address such as `/en/abc` gets Next.js's built-in 404 page.

**Fix:** add a catch-all page that calls `notFound()`. The code is on the [Pages and Features](Pages-and-Features#404-page) page.

### Text is missing in one language only

**Cause:** that language's dictionary is missing a key, or a key is spelled differently.

**Fix:** compare the file with `en.json`. The helper script on the [Internationalization](Internationalization#keeping-translations-in-sync) page lists missing and extra keys.

### The dev server shows a JSON parse error

**Cause:** a syntax error in a dictionary file, usually a trailing comma, a missing comma or an unescaped `"` inside a string.

**Fix:** open the file named in the error and check the lines you changed. Escape quotes inside strings as `\"`.

---

## Content and layout

### An icon does not appear on a card

**Cause:** the `icon` value in the dictionary (or `ctaIcon` on a plan) is not a name registered in `src/resources/icons.js`.

**Fix:** use one of the names listed in [Customization](Customization#icons), or add the icon to `iconLibrary`.

### A premium plan shows fewer features than the JSON has

**Cause:** `PremiumTabs.jsx` shows only the first **8** features for the `personal` tab and the first **6** for every other tab.

**Fix:** move the most important features to the top of the list, or change `visibleFeatureCount` in `src/components/PremiumTabs.jsx`.

### A new command group has no heading

**Cause:** the group label comes from `commands.groups.<key>` in the dictionary.

**Fix:** add the label for the new key to every dictionary.

### A remote image does not load

**Cause:** `next.config.js` allows remote images for Next.js image optimization only from `cdn.discordapp.com` and `media.discordapp.net`.

**Fix:** add your host to `images.remotePatterns` in `next.config.js`, or put the image in `public/img/`.

### Changes do not show up on the live site

**Cause:** pages are pre-rendered at build time, and `npm run start` serves the last build.

**Fix:** run `npm run build` again and restart the server (Vercel does this on every push).

### The site looks different from the defaults on my machine

**Cause:** you may have changed settings in the **Customize** panel while testing. Once UI can keep those choices in the browser's storage, so they may still apply after a reload.

**Fix:** change them back in the panel, clear the site data for `localhost` in your browser, or open the site in a private window to see the defaults from `once-ui.config.js`.

### Link previews show beatra.app

**Cause:** `baseURL` in `src/resources/seo.js` is still `https://beatra.app`.

**Fix:** set it to your domain and rebuild.

---

## FAQ

**Do I need a `.env` file or any environment variables?**
No. The code does not read any environment variables.

**Does the site need a database or a backend?**
No. All content is in the JSON dictionaries and a few arrays in the page files. The site has no API routes.

**Is this the Beatra bot?**
No. This repository is only the website. The footer's GitHub link points to [umutxyp/MusicBot](https://github.com/umutxyp/MusicBot).

**Can I use it for my own bot?**
Yes. It is MIT licensed. Follow the [rebranding checklist](Customization#rebranding-checklist), and replace the legal pages with your own text.

**Can I export it as static HTML?**
Not as it is. The language redirect lives in `src/middleware.js`, which needs a Next.js server or a host that runs Next.js middleware (such as Vercel).

**Which Node.js version should I use?**
22 or newer, as set by the `engines` field in `package.json`. A current LTS release is a safe choice.

**How do I change the price shown on a plan?**
Edit `price` for that plan in `premium.categories` in every dictionary. The "/ month" suffix is `premium.perMonth`.

**Where do the command descriptions come from?**
There are none. The commands page shows command names only, taken from `commandGroups` in `src/app/[locale]/commands/page.jsx`.

**How do I add a page to the header?**
Create the page (see [Customization](Customization#adding-a-new-page)), add a label under `nav` in every dictionary, and add an entry to `navItems` in `src/components/Header.jsx`.

**Still stuck?**
Open an issue on [GitHub](https://github.com/umutxyp/Discord-Bot-Website/issues) with the steps to reproduce, or ask on the [support server](https://discord.gg/ACJQzJuckW).
