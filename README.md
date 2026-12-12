<p align="center"><img height="50" src=".github/assets/logo.svg"></p>

<img src=".github/assets/banner.png" />

# Frappe Vault - Browser Extension

Browser extension for [Frappe Vault](https://github.com/lubusIN/frappe-vault). Search, autofill, and manage credentials directly from your browser.

<a href="https://chromewebstore.google.com/detail/frappe-vault/ljnpblaghkeddioeknlgcoolmomofjlj">
  <img src=".github/assets/chrome-badge.png" alt="Available in the Chrome Web Store" height="50" />
</a>

## Features

- **Domain Matching**: Detects the active tab and brings up matching credentials.
- **Autofill & Copy**: Fill login forms directly or copy usernames, passwords, and tokens.
- **Secret Management**: Search, filter by type, star favorites, and add new secrets.
- **TOTP / 2FA**: Live two-factor authentication codes with countdown timers.
- **Password Generator**: Generate strong passwords on the fly.
- **Keyboard Shortcuts**: Global hotkeys for quick access (`Cmd+Shift+Y` to open, `Cmd+Shift+L` to auto-fill current page, `Cmd+K` to search).
- **Flexible Auth**: Sign in with Frappe user credentials or API tokens.

## Prerequisites

- Node.js 20+
- npm 10+
- A running Frappe instance with [frappe_vault](https://github.com/lubusIN/frappe-vault) installed

## Setup

```bash
git clone https://github.com/lubusIN/frappe-vault-browser-extension.git
cd frappe-vault-browser-extension
npm install
```

## Development

Built with [WXT](https://wxt.dev/), Vue 3, and [frappe-ui](https://github.com/frappe/frappe-ui).

```bash
# Chrome (Manifest V3)
npm run dev

# Firefox (Manifest V2)
npm run dev:firefox
```

## Build

```bash
# Production build (outputs to .output/chrome-mv3)
npm run build

# Firefox build (outputs to .output/firefox-mv2)
npm run build:firefox

# Typecheck
npm run compile
```

## Loading the Extension

### Chrome / Chromium

1. Open `chrome://extensions`.
2. Enable **Developer mode**.
3. Click **Load unpacked** and select `.output/chrome-mv3`.

### Firefox

1. Open `about:debugging#/runtime/this-firefox`.
2. Click **Load Temporary Add-on...**.
3. Select `manifest.json` inside `.output/firefox-mv2`.

## Authentication

When opening the extension popup, enter your Frappe Vault URL (e.g., `https://vault.example.com` or `http://localhost:8000`):

- **User Login**: Standard Frappe account with `Vault User` or `Vault Admin` role.
- **API Token**: API Key and Secret generated under **User > API Access**.

## Releases

Pre-built extension packages are available under [Releases](https://github.com/lubusIN/frappe-vault-browser-extension/releases):

- **Tagged Releases**: Versioned production packages for Chrome and Firefox.
- **Dev Builds**: Bleeding-edge builds updated automatically on pushes to `main` under the [`dev` release tag](https://github.com/lubusIN/frappe-vault-browser-extension/releases/tag/dev).

For release steps, CI workflows, and Chrome Web Store setup, see [RELEASING.md](RELEASING.md).

## Support

This is an open-source project built and maintained by [LUBUS](https://lubus.in) in our own time alongside client work. We respond when we can, and clear, reproducible reports get the fastest answers.

* **Community Help:** Have a question, hit a bug, or want to suggest a feature? [Open an issue](../../issues) or [start a discussion](../../discussions) and we’ll point you in the right direction.
* **Commercial Support:** Need dedicated assistance, custom development, or priority support for your organization? [Book a call](https://book.lubus.in/).
* **Sponsor:** This project stays open and free. If it saves you time or powers your work, [sponsoring on GitHub](https://github.com/sponsors/lubusIN) buys us more time to ship improvements, fix issues faster, and share more tools with the community.

## Contributing

Contributions are welcome!

* **Guidelines:** Review our [Contributing Guidelines](https://github.com/lubusIN/.github/blob/main/CONTRIBUTING.md) before getting started.
* **Security:** Found a vulnerability? Please follow our [Security Policy](https://github.com/lubusIN/.github/blob/main/SECURITY.md) instead of opening a public issue.

## More Frappe Tools

Explore more open-source tools we're building for the Frappe ecosystem.

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/lubusIN/frappe-vault">
        <img src="https://raw.githubusercontent.com/lubusIN/frappe-vault/main/.github/assets/logo.svg" alt="Frappe Vault" height="50">
      </a>
      <br>
      Manage secrets and passwords with Frappe.
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/lubusIN/frappe-local">
        <img src="https://raw.githubusercontent.com/lubusIN/frappe-local/main/.github/assets/logo.svg" alt="Frappe Local" height="50">
      </a>
      <br>
      Manage Frappe benches and sites visually.
    </td>
  </tr>

  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/lubusIN/frappe-playground">
        <img src="https://raw.githubusercontent.com/lubusIN/frappe-playground/main/.github/assets/logo.svg" alt="Frappe Playground" height="50">
      </a>
      <br>
      Run Frappe entirely in your browser.
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/lubusIN/wp-frappe-data-store">
        <img src="https://raw.githubusercontent.com/lubusIN/wp-frappe-data-store/main/.github/assets/logo.svg" alt="WP Frappe Data Store" height="50">
      </a>
      <br>
      React Data store for WordPress.
    </td>
  </tr>
</table>

[Explore all LUBUS projects →](https://github.com/lubusIN)

## Meet Your Artisans

[LUBUS](https://lubus.in/?utm_source=github&utm_medium=open-source&utm_campaign=frappe-vault) is a web design agency based in Mumbai.

<a href="https://book.lubus.in/">
<img src="https://raw.githubusercontent.com/lubusIN/.github/refs/heads/main/profile/banner.png" />
</a>

## License

Frappe Vault Browser Extension is open-source software licensed under the [MIT License](LICENSE).
