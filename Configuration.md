# Configuration

The Beatra website has **no environment variables** and **no `.env` file**. The code never reads `process.env`. Every setting is a constant in a source file, so you change it by editing that file and rebuilding.

This page lists every setting in the code, with its default value and where it is used. For step-by-step rebranding, see [Customization](Customization).

| File | What it controls |
| --- | --- |
| `src/resources/constants.js` | External links (invite, support, premium, vote, GitHub, socials) |
| `src/resources/seo.js` | The public site address (`baseURL`) and an organization object |
| `src/i18n/config.js` | Supported languages, default language, language display names |
| `src/middleware.js` | Language detection, the `locale` cookie, which paths are redirected |
| `src/resources/once-ui.config.js` | Theme style and fonts |
| `src/resources/custom.css` | Global CSS overrides, including font scaling |
| `next.config.js` | Next.js options: strict mode, Sass, remote images, build warnings |
| `src/app/[locale]/layout.jsx` | Page metadata: titles, canonical, `hreflang`, Open Graph, Twitter card, icons |
| `package.json` | npm scripts, dependency versions and the required Node.js version (`engines`) |

---

## Links: `src/resources/constants.js`

| Constant | Default value | Where it is used |
| --- | --- | --- |
| `INVITE_URL` | `https://discord.com/oauth2/authorize?client_id=774043716797071371&permissions=277028620608&scope=bot%20applications.commands` | Header **Invite** button (desktop and mobile), home hero button, home bottom call-to-action, commands page invite button, footer **Invite Bot** link |
| `DISCORD_URL` | `https://discord.gg/ACJQzJuckW` | Header **Support** link (desktop and mobile), home **Join Support Server** button, commands page support button, footer **Support Server** link, footer Discord icon |
| `PREMIUM_URL` | `https://beatra.app/premium` | The button on **every** plan card on the premium page |
| `VOTE_URL` | `https://top.gg/bot/774043716797071371/vote` | Commands page vote button, footer **Vote Bot** link |
| `GITHUB_URL` | `https://github.com/umutxyp/MusicBot` | Footer **GitHub** link and GitHub icon |
| `YOUTUBE_URL` | `https://youtube.com/@beatrabot` | Footer YouTube icon |
| `TWITTER_URL` | `https://x.com/beatraofficial` | Footer X icon |
| `INSTAGRAM_URL` | `https://instagram.com/beatra.app` | Footer Instagram icon |

> **Note:** Two links are written directly in `src/components/Footer.jsx` instead of `constants.js`: the copyright link `https://beatra.app` and the credit link `https://codeshare.me`.

---

## Site address: `src/resources/seo.js`

| Export | Default | Used for |
| --- | --- | --- |
| `baseURL` | `"https://beatra.app"` | `metadataBase`, the canonical URL `${baseURL}/${locale}`, the `hreflang` alternates for every language, and the Open Graph `url`. |
| `schema` | `{ type: "Organization", name: "Beatra", email: "support@beatra.app" }` | Exported but not used by any page in the current code. |

> **Note:** If you host the site on another domain, change `baseURL`. Otherwise search engines and link previews will point to `beatra.app`.

---

## Languages: `src/i18n/config.js`

| Export | Default | Meaning |
| --- | --- | --- |
| `locales` | `["en", "tr", "es", "pt", "fr", "de", "ru"]` | Every language the site builds and accepts in the URL. |
| `defaultLocale` | `"en"` | Used when no cookie or browser language matches, and as the fallback in `getDictionary()` and the 404 page. |
| `localeNames` | `en: "English"`, `tr: "Türkçe"`, `es: "Español"`, `pt: "Português"`, `fr: "Français"`, `de: "Deutsch"`, `ru: "Русский"` | Names shown in the language dropdown. |

Adding a language touches more than this file. Follow the checklist in [Internationalization](Internationalization#adding-a-language).

---

## Language detection: `src/middleware.js` and the switcher

| Setting | Value | Notes |
| --- | --- | --- |
| Cookie name | `locale` | Read by the middleware, written by `LanguageSwitcher.jsx`. |
| Cookie attributes | `path=/; max-age=31536000` | 31,536,000 seconds = 365 days. |
| Detection order | 1. `locale` cookie (if it is in `locales`) → 2. `Accept-Language` header → 3. `defaultLocale` | |
| Header matching | First **two letters** of each `Accept-Language` entry, lower-cased | `de-AT` matches `de`. A locale code longer than two letters can never be matched this way. |
| Paths that skip the middleware | `matcher: ["/((?!_next\|api\|img\|favicon.ico\|manifest.json).*)"]` | Anything starting with `_next`, `api`, `img`, `favicon.ico` or `manifest.json` is not redirected. |

> **Note:** Files you add to `public/` outside `public/img/` (for example `robots.txt`) will be redirected to `/<locale>/robots.txt` and return 404 unless you add them to the matcher. See [Troubleshooting](Troubleshooting#a-new-file-in-public-returns-404).

---

## Theme: `src/resources/once-ui.config.js`

The `style` object is passed to Once UI's `ThemeInit` (in `layout.jsx`) and `ThemeProvider` (in `Providers.jsx`).

| Key | Default | What it sets |
| --- | --- | --- |
| `theme` | `"dark"` | Initial theme given to `ThemeInit`. `Providers.jsx` separately passes `theme="system"` to `ThemeProvider`. |
| `neutral` | `"slate"` | Neutral (gray) color scale |
| `brand` | `"blue"` | Brand color scale (buttons, highlights) |
| `accent` | `"cyan"` | Accent color scale |
| `solid` | `"contrast"` | Color style of solid elements such as primary buttons |
| `solidStyle` | `"flat"` | Look of solid elements |
| `border` | `"conservative"` | Border radius style |
| `surface` | `"filled"` | Surface style of cards and panels |
| `transition` | `"all"` | Which UI transitions are enabled |
| `scaling` | `"80"` | Overall UI scale. `custom.css` sets the font scaling for `[data-scaling="80"]` to `13px` (desktop), `13px` (tablet) and `12px` (mobile). |

Visitors can preview other values at any time with the **Customize** button in the header, which opens Once UI's `StylePanel`. Your defaults stay in this file.

### Fonts

Fonts are loaded with `next/font/google`, each with `subsets: ["latin"]` and `display: "swap"`.

| Role | Font | CSS variable |
| --- | --- | --- |
| Headings | Outfit | `--font-heading` |
| Body text | Inter | `--font-body` |
| Labels | Inter | `--font-label` |
| Code | JetBrains Mono | `--font-code` |

---

## Next.js: `next.config.js`

| Option | Value | Why |
| --- | --- | --- |
| `reactStrictMode` | `true` | React strict mode in development. |
| `sassOptions.compiler` | `"modern"` | Uses the modern Sass compiler API. |
| `sassOptions.quietDeps` | `true` | Hides warnings coming from dependency stylesheets. |
| `sassOptions.silenceDeprecations` | `["legacy-js-api", "import"]` | Silences these two Sass deprecation warnings. |
| `images.remotePatterns` | `https://cdn.discordapp.com`, `https://media.discordapp.net` | The only remote hosts allowed for Next.js image optimization. |
| `webpack` → `ignoreWarnings` | Ignores warnings from `@once-ui-system/core` that contain "Sass @import rules are deprecated" | Keeps the build output clean. |

---

## Metadata: `src/app/[locale]/layout.jsx`

| Field | Value |
| --- | --- |
| `title`, `description` | `meta.title` and `meta.description` from the active dictionary |
| `metadataBase` | `new URL(baseURL)` |
| `alternates.canonical` | `${baseURL}/${locale}` |
| `alternates.languages` | One entry per locale: `${baseURL}/<locale>` |
| `openGraph` | Title, description, `url`, `siteName: "Beatra"`, image `/img/og-image.png` (1200 × 630, alt "Beatra"), `locale`, `type: "website"` |
| `twitter` | `card: "summary_large_image"`, title, description, image `/img/og-image.png` |
| `icons.icon` | `/img/favicon-32.png` (32 × 32) and `/img/logo-192.png` (192 × 192) |
| `icons.apple` | `/img/apple-touch-icon.png` |

Sub-pages override only the title (and on some pages the description):

| Page | Title format | Description |
| --- | --- | --- |
| Commands | `${commands.title} — Beatra` | `commands.subtitle` |
| Premium | `${premium.title} - Beatra` | `premium.subtitle` |
| Partners | `${partners.title} — Beatra` | `partners.subtitle` |
| Terms of Service | `${tos.title} — Beatra` | (inherited) |
| Privacy Policy | `${privacy.title} — Beatra` | (inherited) |

---

## Values inside components

A few settings are constants inside components rather than in `resources/`:

| Where | Setting | Default |
| --- | --- | --- |
| `src/components/PremiumTabs.jsx` | Features shown per plan card | `8` for the `personal` category, `6` for all others |
| `src/components/PremiumTabs.jsx` | Default tab | The first entry of `premium.categories` |
| `src/components/PremiumTabs.jsx` | Plan button icon | `plan.ctaIcon`, or `"sparkles"` if missing |
| `src/app/[locale]/commands/page.jsx` | `commandGroups` | `playback`, `queue`, `utility` with 26 command names (see [Pages and Features](Pages-and-Features#commands-page)) |
| `src/app/[locale]/partners/page.jsx` | `products` | Codeshare, Beatra, Sylon, McStat (see [Pages and Features](Pages-and-Features#partners-page)) |
| `src/resources/custom.css` | Premium feature list height | `max-height: 320px`, scrolls when longer (removed at `max-width: 768px`, where the whole list is shown) |
| `src/components/Header.jsx`, `Footer.jsx` | Logo and brand label | `/img/logo-192.png` and the text `Beatra` |
| `src/components/Footer.jsx` | Copyright and credit links | `https://beatra.app` and `https://codeshare.me` |

---

## npm scripts: `package.json`

| Script | Command |
| --- | --- |
| `dev` | `next dev` |
| `build` | `next build` |
| `start` | `next start` |
| `lint` | `next lint` |

Package name `beatra`, version `2.0.0`, `"private": true`, and `"engines": { "node": ">=22" }` (the site needs Node.js 22 or newer; see [Installation](Installation#requirements)).

> **Note:** `next dev` and `next start` listen on port **3000** by default. That is Next.js behavior, not a repo setting. Change it with `-p`, for example `npm run start -- -p 8080`. Next.js also honors a `PORT` environment variable (`PORT=8080 npm run start`), which many hosts set for you; the repo's own code still reads no environment variables.
