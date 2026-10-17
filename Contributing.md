# Contributing

Issues and pull requests are welcome. Fixes, better translations, layout improvements on small screens and documentation updates are all useful.

---

## Workflow

1. **Fork** [umutxyp/Discord-Bot-Website](https://github.com/umutxyp/Discord-Bot-Website) and clone your fork.
2. Create a branch for your change:
   ```bash
   git checkout -b fix/premium-tabs-mobile
   ```
3. Install and run the site:
   ```bash
   npm install
   npm run dev
   ```
4. Make your change and check it in the browser.
5. Before you open a pull request, go through the checklist below.
6. Push the branch and open a pull request against `main`. Describe what changed and why, and add screenshots for visual changes (desktop and mobile). The repository's `.github/CODEOWNERS` file assigns every change to the maintainer ([@umutxyp](https://github.com/umutxyp)) for review.

### Pull request checklist

These three points come from the project README:

- [ ] **Translations are synchronized.** If you added or changed a key in one dictionary, the same key exists in all seven files in `src/i18n/dictionaries/`.
- [ ] **Responsive layouts still work** on mobile and desktop. Check at least a phone width (the CSS has breakpoints at 768 px and 420 px) and a desktop width.
- [ ] **A production build passes:**
  ```bash
  npm run build
  ```

---

## Code style

The repository has no formatter or linter configuration, so follow the style of the existing files:

| Topic | Convention in the code |
| --- | --- |
| Language | JavaScript with JSX (`.jsx` for components and pages, `.js` for config). No TypeScript. |
| Formatting | 4-space indentation, double quotes, semicolons. |
| Components | Function components. Shared components use named exports (`export function Header`); pages and layouts use `export default`. |
| Server and client | Pages and the layout are server components that `await params` and call `getDictionary()`. Files that use hooks or browser APIs start with `"use client"` (`Header.jsx`, `LanguageSwitcher.jsx`, `StyleCustomizer.jsx`, `PremiumTabs.jsx`, `Providers.jsx`, `not-found.jsx`). |
| Layout | Once UI components (`Column`, `Row`, `Grid`, `Heading`, `Text`, `Button`, ...) with their spacing and responsive props (`s`, `m`) instead of raw HTML and new CSS where possible. |
| Custom CSS | In `src/resources/custom.css`, with class names grouped by area (`site-header-*`, `language-*`, `premium-*`, `customizer-*`, `site-footer-*`). |
| Text | Visible text goes into the dictionaries, never directly into JSX. The current exceptions are the command names and the partner cards. |
| Links | External URLs belong in `src/resources/constants.js`. |
| Icons | Register new icons in `src/resources/icons.js` and refer to them by name. |

### Useful scripts

| Command | Purpose |
| --- | --- |
| `npm run dev` | Development server on port 3000 |
| `npm run build` | Production build (required before every PR) |
| `npm run start` | Serve the production build |
| `npm run lint` | `next lint` (no ESLint config is included, so the first run asks you to create one; Next.js 15.5 and later also mark `next lint` as deprecated) |

The repository has no automated tests, so the production build and a manual check in the browser are the verification steps.

---

## Translating

Translations are one of the easiest ways to help:

- Improve an existing language by editing its file in `src/i18n/dictionaries/`.
- Keep every key, and keep placeholders such as `{name}` unchanged.
- To add a new language, follow [Internationalization](Internationalization#adding-a-language). Remember the fourth step (`not-found.jsx`), which the README does not list.

---

## Reporting bugs

Open an issue on [GitHub Issues](https://github.com/umutxyp/Discord-Bot-Website/issues) and include:

- the **URL** where it happens, including the language (for example `/de/premium`);
- your **browser** and **screen size** or device;
- **steps to reproduce**, what you expected, and what happened instead;
- a **screenshot**, and any error from the browser console;
- for build or install problems: your Node.js version (`node -v`), the command you ran and the full error output.

Search existing issues first; someone may already have reported it.

---

## Reporting security issues

Please **do not** open a public issue for a security problem. The repository's `SECURITY.md` asks you to report it privately through GitHub instead:

**[Report a vulnerability](https://github.com/umutxyp/Discord-Bot-Website/security/advisories/new)** (also reachable from **Security → Report a vulnerability** on the repository).

- Include what you found, how to reproduce it, and what an attacker could do with it.
- Security fixes are made on the latest version in the `main` branch, so check that the problem still exists there before reporting.
- The fix is published together with a security advisory that credits you, unless you prefer otherwise.

Never commit tokens, API keys or passwords. If a secret was ever pushed, revoke it and create a new one: removing it from the code is not enough.

---

## License

By contributing, you agree that your contribution is released under the project's [MIT License](https://github.com/umutxyp/Discord-Bot-Website/blob/main/LICENSE).

Thank you for helping. The project is maintained by **Umut Bayraktar** ([@umutxyp](https://github.com/umutxyp)) as part of the [Codeshare](https://codeshare.me) product family.
