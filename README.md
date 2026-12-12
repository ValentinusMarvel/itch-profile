# itch-profile

Custom CSS and HTML theme for [valentinusmarvel.itch.io](https://valentinusmarvel.itch.io).

itch.io limits profile Custom CSS to 5,120 characters, so this repository hosts the full stylesheet and delivers it through jsDelivr using `@import`.

## Repository structure

- `profile.css`: full stylesheet scoped under `.user_page` (sunlit parallax sky, clouds, booklet bio card, 3+2 game grid, custom cursors, responsive layout, and reduced-motion rules)
- `bio.html`: profile bio markup using `custom-` class prefixes and no HTML comments
- `itch-import.css`: short loader snippet to paste into itch.io Edit theme -> Custom CSS
- `preview.html`: local browser preview replicating itch.io live profile DOM, `mode_column`, sibling `.footer`, and hidden game states
- `assets/cursor-default.png` and `assets/cursor-hover.png`: 32x32 pixel cursor source files (hosted on `img.itch.zone` for live use)

## How to install on itch.io

1. Open **Edit profile -> Profile**, switch to HTML mode (`<>`), paste the contents of `bio.html`, and click **Save**.
2. Open your profile page and click **Edit theme**.
3. Under **MY PROJECTS -> Layout**, select **Grid** (and move any hidden games to the bottom of the list).
4. Paste the contents of `itch-import.css` into **Custom CSS** and click **Save**.

## Updating the theme

Edit `profile.css` locally and preview changes in `preview.html`. When ready to publish:

```bash
git add profile.css
git commit -m "style: update profile theme"
git tag v1.0.2
git push origin main --tags
```

Then update `@v1.0.1` to `@v1.0.2` in itch.io's **Custom CSS** box so jsDelivr serves the new version immediately without waiting for branch cache expiration.

## Compliance with itch.io CSS rules

- All style rules are scoped inside `.user_page` so itch.io's global header and editor bars stay untouched.
- Every custom HTML class in `bio.html` uses the `custom-` prefix and avoids `<script>`, `<style>`, `<svg>`, and `<iframe>`.
- Native header, profile links, and footer stay visible and accessible.
- Hidden projects stay hidden (`display: none !important`).
- Animations respect `@media (prefers-reduced-motion: reduce)`.
