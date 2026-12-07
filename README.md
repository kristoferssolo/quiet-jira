# Quiet Jira

Firefox and Chrome extension with quality-of-life fixes for Jira Cloud.

<p>
  <a href="https://chromewebstore.google.com/detail/ogagdbinlldipoeilhbfdjdohlaafnkm">
    <picture>
      <source srcset="docs/badges/chrome-web-store-dark.png" media="(prefers-color-scheme: dark)" />
      <img height="58" src="docs/badges/chrome-web-store-light.png" alt="Available in the Chrome Web Store" />
    </picture>
  </a>
  <a href="https://addons.mozilla.org/firefox/addon/1347f9fe83c54311966d/">
    <picture>
      <source srcset="docs/badges/firefox-add-ons-dark.png" media="(prefers-color-scheme: dark)" />
      <img height="58" src="docs/badges/firefox-add-ons-light.png" alt="Get the add-on for Firefox" />
    </picture>
  </a>
</p>

Both store versions update themselves.

## Fixes

- Auto-expands issue descriptions by clicking "Show full description".
- Double- and triple-clicking text in the description and other rich text
  fields selects it instead of opening the editor. A single click still edits,
  after a 500 ms delay. This assumes the default OS double-click speed; with a
  slower setting, a slow double-click can still open the editor.

## Development

| `mise run`      | Alias | Does                                           |
| --------------- | ----- | ---------------------------------------------- |
| `fmt`           | `f`   | Format with oxfmt                              |
| `fmt:check`     | `fc`  | Check formatting                               |
| `lint`          | `l`   | oxlint and `web-ext lint`                      |
| `check`         | `c`   | `fmt:check` and `lint`                         |
| `build`         | `b`   | Both builds into `web-ext-artifacts/`          |
| `build:firefox` | `bf`  | Unsigned `.xpi`                                |
| `build:chrome`  | `bc`  | `.zip`                                         |
| `changelog`     |       | Regenerate `CHANGELOG.md` (`--tag v<version>`) |

## License

Licensed under either of [Apache License, Version 2.0](LICENSE-APACHE) or
[MIT license](LICENSE-MIT) at your option.
