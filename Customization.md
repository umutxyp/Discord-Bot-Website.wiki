# Customization

Want to use this site for your own Discord bot? Everything you need to change is in a handful of files. This page walks through each one.

![Where to change what](images/customize-map.png)

> **Note:** While `npm run dev` is running, most changes reload in the browser on their own. For production, run `npm run build` again after every change.

---

## Rebranding checklist

Work through this list in order and you will have a site that is fully yours:

1. **Links**: set your invite, support, premium, vote, GitHub and social URLs in `src/resources/constants.js`.
2. **Site address**: set `baseURL` in `src/resources/seo.js` to your domain.
3. **Text**: edit the dictionaries in `src/i18n/dictionaries/` (all seven files, or remove the languages you do not need).
4. **Footer extras**: change the hard-coded `https://beatra.app` copyright link and the `https://codeshare.me` credit link in `src/components/Footer.jsx` if needed.
5. **Brand name**: the word "Beatra" also appears directly in `Header.jsx`, `Footer.jsx` (logo alt text and label), `layout.jsx` (`siteName` and the Open Graph alt text) and the page titles in each `page.jsx` (for example `— Beatra`).
6. **Commands**: replace `commandGroups` in `src/app/[locale]/commands/page.jsx`.
7. **Premium plans**: edit `premium.categories` in every dictionary, or remove the page.
8. **Partners**: replace the `products` array in `src/app/[locale]/partners/page.jsx`.
9. **Legal pages**: rewrite `tos` and `privacy` in every dictionary.
10. **Images**: replace the files in `public/img/`.
11. **Theme**: pick colors and fonts in `src/resources/once-ui.config.js`.
12. Run `npm run build` and check every page in every language.

---

## Links

Open `src/resources/constants.js` and change the values:

```js
export const INVITE_URL = "https://discord.com/oauth2/authorize?client_id=YOUR_CLIENT_ID&permissions=...&scope=bot%20applications.commands";
export const DISCORD_URL = "https://discord.gg/your-invite";
export const PREMIUM_URL = "https://your-site.example/premium";
export const VOTE_URL = "https://top.gg/bot/YOUR_BOT_ID/vote";
export const GITHUB_URL = "https://github.com/you/your-bot";
export const YOUTUBE_URL = "https://youtube.com/@you";
export const TWITTER_URL = "https://x.com/you";
export const INSTAGRAM_URL = "https://instagram.com/you";
```

Where each one appears is listed in [Configuration](Configuration#links-srcresourcesconstantsjs).

> **Note:** To remove a social icon, delete its entry from the `socials` array in `src/components/Footer.jsx`.

---

## Text and translations

All visible text, except the command names and the partner cards, comes from `src/i18n/dictionaries/<locale>.json`. The top-level sections are:

| Key | Used by |
| --- | --- |
| `meta` | Page `<title>` and description for the whole site |
| `nav` | Header links, the invite button, the customizer title and close label |
| `hero`, `stats`, `howItWorks`, `features`, `homePremium`, `experience`, `cta` | Home page |
| `footer` | Footer description, column titles, link labels and the credit line |
| `commands` | Commands page title, subtitle, group labels and buttons |
| `premium` | Premium page title, tabs, plans, highlights and FAQ |
| `partners` | Partners page title and subtitle |
| `tos`, `privacy` | Legal pages |
| `notFound` | 404 page |

Rules that keep the site from breaking:

- **Keep the same keys in every language file.** All seven files currently have exactly the same structure. A key missing in one language shows up as empty text or an error on that language only.
- **Keep `{name}` in `footer.credit`.** The footer splits the string at `{name}` and inserts the Codeshare link there.
- **`stats` is rendered in full.** Every entry inside `stats` becomes a stat on the home page, in object order. Add or remove entries freely.
- **`icon` values must exist in `src/resources/icons.js`** (see [Icons](#icons)).
- JSON does not allow trailing commas or comments. If the dev server shows a JSON parse error, check the last line you edited.

### Keys that exist but are not rendered

The dictionaries carry some keys that the current pages do not display. You can leave them, but translate them too so the files stay in sync:

`hero.eyebrow`, `hero.highlights`, `features.eyebrow`, `howItWorks.eyebrow`, `homePremium.eyebrow`, `homePremium.highlights`, `experience.eyebrow`, `footer.status`, `footer.site.commands`, `footer.site.partners`, `partners.codeshare`, `partners.productsTitle`, `partners.productsSubtitle`, `premium.eyebrow`, `premium.comparisonEyebrow`, `premium.plans`, `premium.moreIncluded`, and inside `premium.categories`: `eyebrow`, `columns`, and the plan fields `featured`, `selectorLabel`, `selectedServer`, `manageLabel`.

> **Note:** The footer's **Site** column uses `nav.commands`, `nav.premium` and `nav.partners` for its labels, not the `footer.site.*` keys.

---

## Theme and fonts

Edit the `style` object in `src/resources/once-ui.config.js`:

```js
export const style = {
    theme: "dark",
    neutral: "slate",
    brand: "blue",
    accent: "cyan",
    solid: "contrast",
    solidStyle: "flat",
    border: "conservative",
    surface: "filled",
    transition: "all",
    scaling: "80"
};
```

- Change `brand` and `accent` to switch the main colors.
- The easiest way to choose values is the **Customize** button in the site header. It opens Once UI's style panel, so you can try options live and then copy the ones you like into this file.
- `scaling: "80"` pairs with the `[data-scaling="80"]` rule at the top of `src/resources/custom.css`, which sets the base font size. If you change `scaling`, review that rule too.
- `Providers.jsx` passes `theme="system"` to `ThemeProvider`, while `ThemeInit` in `layout.jsx` receives `style.theme`. Check both if you change the default theme.

Fonts are defined at the top of the same file with `next/font/google`. To use another Google font, import it and replace one of `heading`, `body`, `label` or `code`, keeping the same `variable` name (for example `--font-heading`).

Global CSS overrides (header links, language menu, premium cards, customizer modal, footer, mobile fixes) are in `src/resources/custom.css`.

---

## Commands list

The command names are in `src/app/[locale]/commands/page.jsx`:

```js
const commandGroups = [
    { key: "playback", commands: ["play", "pause", "resume", "stop", "skip", "back", "seek", "volume", "loop", "autoplay", "filter"] },
    { key: "queue", commands: ["queue", "shuffle", "clear", "playlist", "save", "search", "nowplaying"] },
    { key: "utility", commands: ["channel", "dj", "language", "servers", "statistic", "time", "help", "ping"] }
];
```

- To add or remove a command, edit the `commands` array of a group.
- To add a **new group**, add an object with a new `key`, then add a label for that key under `commands.groups` in **every** dictionary. Without it the group heading is empty.

---

## Premium plans

Plans live in each dictionary under `premium.categories`. One category is one tab:

```json
{
    "key": "personal",
    "label": "Personal",
    "title": "Personal upgrades",
    "subtitle": "Upgrade your own Beatra experience everywhere you listen.",
    "plans": [
        {
            "name": "Premium",
            "price": "$1.49",
            "badge": "Most popular",
            "description": "Best for active listeners.",
            "cta": "Get Premium",
            "features": ["Queue up to 2,000 tracks", "..."]
        }
    ]
}
```

| Field | Required | Notes |
| --- | --- | --- |
| `key` | Yes | Unique per tab. `personal` shows 8 features per card; any other key shows 6. `personal` and `custom` also get the two-card CSS layout. |
| `label` | Yes | Tab text. |
| `title`, `subtitle` | Yes | Shown above the cards when the tab is active. |
| `plans[].name` | Yes | Also used as the React key, so keep names unique inside a tab. |
| `plans[].price` | Yes | Free text, followed by `premium.perMonth`. |
| `plans[].description` | Yes | One short line. The name and description are kept on one line by CSS and cut off with "…" when too long. |
| `plans[].cta` | Yes | Button text. |
| `plans[].features` | Yes | Array of strings. Only the first 8 or 6 are shown. |
| `plans[].badge` | No | Small tag next to the name. |
| `plans[].kicker` | No | Small line above the name. |
| `plans[].ctaIcon` | No | Icon name for the button, default `sparkles`. |

To change how many features are shown, edit this line in `src/components/PremiumTabs.jsx`:

```js
const visibleFeatureCount = activeCategory.key === "personal" ? 8 : 6;
```

Every plan button links to `PREMIUM_URL`. If you need a different link per plan, that requires a code change in `PremiumTabs.jsx`.

The highlight cards (`premium.highlights`, each with `icon`, `title`, `description`) and the FAQ (`premium.faq`, each with `question` and `answer`) are plain arrays you can edit freely.

---

## Partners

The partner cards are the `products` array at the top of `src/app/[locale]/partners/page.jsx`. Each entry has:

| Field | Example |
| --- | --- |
| `name` | `"Codeshare"` |
| `href` | `"https://codeshare.me"` |
| `logo` | `"/img/products/codeshare.png"` (file in `public/img/products/`) |
| `badge` | `"Flagship"` |
| `tagline` | `"Code & Digital Marketplace"` |
| `description` | One or two sentences |
| `tags` | `["Code Marketplace", "Developer Services"]` |

These strings are not translated. If you want translated partner text, move it into the dictionaries and read it from `dict` like the other pages do.

---

## Legal pages

`tos` and `privacy` in each dictionary have this shape:

```json
"tos": {
    "title": "Terms of Service",
    "updated": "Last updated: July 13, 2026",
    "sections": [
        { "heading": "Acceptance", "text": "Using Beatra means you agree to these terms." },
        { "heading": "User responsibilities", "items": ["First rule", "Second rule"] }
    ]
}
```

A section can have `text`, `items`, or both. The privacy page also renders an optional `note` under a section; the terms page does not. Section headings must be unique inside a page (they are used as React keys).

---

## Icons

Dictionary `icon` fields (home features, home experience items, premium highlights) and the plan `ctaIcon` must use a name registered in `src/resources/icons.js`:

| Name | Icon | Name | Icon |
| --- | --- | --- | --- |
| `home` | `HiOutlineHome` | `sparkles` | `HiOutlineSparkles` |
| `terminal` | `HiOutlineCommandLine` | `music` | `HiOutlineMusicalNote` |
| `star` | `HiOutlineStar` | `clock` | `HiOutlineClock` |
| `lifebuoy` | `HiOutlineLifebuoy` | `queue` | `HiOutlineQueueList` |
| `sliders` | `HiOutlineAdjustmentsHorizontal` | `volume` | `HiOutlineSpeakerWave` |
| `menu` | `HiOutlineBars3` | `play` | `HiOutlinePlayCircle` |
| `language` | `HiOutlineLanguage` | `chevronDown` | `HiOutlineChevronDown` |
| `bolt` | `HiOutlineBolt` | `close` | `HiOutlineXMark` |
| `users` | `HiOutlineUsers` | `discord` | `FaDiscord` |
| `rocket` | `HiOutlineRocketLaunch` | `github` | `FaGithub` |
| `document` | `HiOutlineDocumentText` | `youtube` | `FaYoutube` |
| `shieldCheck` | `HiOutlineShieldCheck` | `twitter` | `FaXTwitter` |
| | | `instagram` | `FaInstagram` |

To add an icon, import it from `react-icons` in `icons.js` and add it to `iconLibrary` under a new name.

---

## Images

Replace these files and keep the same names, so no code change is needed:

| File | Size in the repo | Used for |
| --- | --- | --- |
| `public/img/logo-192.png` | 192 × 192 | Header and footer logo, 192 px icon |
| `public/img/logo.png` | 512 × 512 | Full-size logo (kept in the repo; the current code uses `logo-192.png`) |
| `public/img/og-image.png` | 1200 × 630 | Open Graph and Twitter link previews (the metadata declares 1200 × 630) |
| `public/img/favicon-32.png` | 32 × 32 | Browser tab icon |
| `public/img/apple-touch-icon.png` | 180 × 180 | iOS home screen icon |
| `public/favicon.ico` | 48 × 48 | Classic favicon that browsers request at `/favicon.ico` (not listed in the metadata; the middleware lets this path through) |
| `public/img/products/*.png` | 128 × 128 | Partner logos |

---

## Adding a new page

Pages follow one pattern. For example, to add `/<locale>/faq`:

1. Create `src/app/[locale]/faq/page.jsx`:
   ```jsx
   import { Column, Heading, Text } from "@once-ui-system/core";
   import { getDictionary } from "../../../i18n/getDictionary";

   export async function generateMetadata({ params }) {
       const { locale } = await params;
       const dict = await getDictionary(locale);
       return { title: `${dict.faq.title} — Beatra` };
   }

   export default async function Faq({ params }) {
       const { locale } = await params;
       const dict = await getDictionary(locale);

       return (
           <Column fillWidth horizontal="center" paddingY="64" paddingX="24">
               <Column fillWidth maxWidth="s" gap="16">
                   <Heading as="h1" variant="display-strong-xs">{dict.faq.title}</Heading>
                   <Text variant="body-default-m" onBackground="neutral-weak">{dict.faq.intro}</Text>
               </Column>
           </Column>
       );
   }
   ```
2. Add a `faq` object (`title`, `intro`) to **all seven** dictionaries.
3. Add a link: a new entry in `navItems` in `src/components/Header.jsx` (with a label key in `nav`) and/or in `linkColumns` in `src/components/Footer.jsx`.
4. Run `npm run dev` and open `/en/faq`.

The page is pre-rendered for every language automatically, because the layout's `generateStaticParams()` covers all locales.

---

## SEO notes

- The layout sets the canonical URL and Open Graph `url` to `<baseURL>/<locale>`. Sub-pages only override the title (and some the description), so they inherit that canonical URL and Open Graph URL. If you want a page-specific canonical URL, return `alternates` (and `openGraph`) from that page's `generateMetadata`.
- `meta.title` and `meta.description` in each dictionary are the default title and description for that language.
