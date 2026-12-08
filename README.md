# MJML boilerplate

Company-style starting point for email templates. Source `.mjml` in `src/` compiles to HTML in `dist/`. Layout uses `mj-include` partials and a shared `styles/` design system copied from `0_basics`.

## Requirements

- [Node.js](https://nodejs.org/) (LTS)

## Setup

```
npm install
mkdir dist
```

## Scripts

| Command         | Description                                                                     |
| --------------- | ------------------------------------------------------------------------------- |
| `npm run build` | Compiles `src/*.mjml` → `dist/` (includes enabled)                              |
| `npm run watch` | Rebuild on `.mjml` or `.css` save (nodemon; MJML `-w` is unreliable on Windows) |

Only campaign files in `src/*.mjml` are compiled. Partials and style fragments are included from those files and are not built on their own.

## Project layout

```
src/
  index.mjml              # campaign template: <mj-head> includes + <mj-body>
  partials/
    header.mjml           # fragment only — no <mjml> root
    footer.mjml
  styles/
    lib/                  # system defaults — avoid editing
    mj-class-user.mjml    # brand mj-class tokens
    css-class-user.css    # brand css-class rules
    media-queries.css     # mobile (e.g. .mq-hide-mobile)
    components/           # mso-sup.mjml, mj-list.css, …
dist/
  index.html              # generated — do not edit
```

## How `index.mjml` is structured

`**<mj-head>**` (order matters):

1.  `mj-title` (optional `mj-preview`)
2.  MJML includes: `lib` reset → padding → text-styles → `mj-class-user.mjml`
3.  `mj-breakpoint width="599px"`
4.  CSS includes: `media-queries.css`, `lib` helpers (`type="css"`, `css-inline="inline"`), `css-class-user.css`, component CSS

`**<mj-body>**`:

1.  `mso-sup.mjml` (Outlook helpers)
2.  `partials/header.mjml`
3.  Campaign sections
4.  `partials/footer.mjml`

Include paths are relative to the file that includes them (`./partials/...` from `src/index.mjml`).

## Two styling systems

| System   | Defined in                                            | On the tag                |
| -------- | ----------------------------------------------------- | ------------------------- |
| **MJML** | `*.mjml` in `styles/` (`mj-class` in `mj-attributes`) | `mj-class="fs-16 p-16"`   |
| **CSS**  | `*.css` in `styles/`                                  | `css-class="text-center"` |

- Padding and typography often exist in both systems. Pick one per property on an element.
- Spacing between blocks: prefer `mj-spacer` or padding classes. Margin utilities are unreliable in email clients.
- Reset is `mj-class-helper-reset.mjml` only (no CSS reset file).
- Brand tokens live in `mj-class-user.mjml` and `css-class-user.css`. `styles/lib/` is for shared helpers.

## Includes (MJML 5)

`mj-include` is off by default. This repo enables it in `package.json`:

`--config.allowIncludes true`

Editor preview needs the same flag: **MJML Official** (`mjmlio.vscode-mjml`), language mode **MJML**, and `mjml.allowIncludes` (already set in `.vscode/settings.json`).

## Variables and images

MJML does not replace merge tags. Placeholders such as `{{firstName}}` pass through to HTML and are filled later by the ESP.

Images use public HTTPS URLs. Heroes are typically `width="600px"` and `fluid-on-mobile="true"`. Prefer JPG or PNG.

## Links

- [MJML documentation](https://documentation.mjml.io/)
