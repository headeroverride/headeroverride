# Header Override

Header Override is an open-source extension for Chrome, Firefox, and Edge that lets you modify HTTP request and response headers and cookies. Scope a rule to one website with a URL filter, or switch between local profiles for development and QA. You can import and export selected profiles as JSON.

[Install for Chrome](https://chromewebstore.google.com/detail/gkobmjeklkiepibofnghbkcjiphjacfm) · [Install for Firefox](https://addons.mozilla.org/en-US/firefox/addon/headeroverride) · [Install for Edge](https://microsoftedge.microsoft.com/addons/detail/albhpnnccbkfkloddpaecdmhpnmnldhn) · [Website](https://headeroverride.com/)

## How do I change the user agent for one website?

Give requests to your test site a recognizable `User-Agent` value so you can find them in your server logs.

1. Open Header Override, select **Headers**, and click **+** beside **Request**.
2. Enter `User-Agent` in **Header** and `QA-Browser/1.0` in **Value**. Keep the operation set to **=** (Set).
3. Open the rule’s URL filter, choose **URL pattern**, enter `|https://example.com/*`, and click **Save**. Replace `example.com` with the exact host you want to test.
4. Enable the rule and the extension. Open the browser’s developer tools, select **Network**, and reload the site. Select the page request and look for `User-Agent: QA-Browser/1.0` under **Request Headers**.

Switch off the rule and reload to send the browser’s default user agent again.

![Header Override showing a User-Agent request header set to QA-Browser/1.0 with a URL pattern scoped to example.com](docs/request-header-rule.png)

## Guides

- [Change the user agent in Chrome, Firefox, or Edge](https://headeroverride.com/guides/change-user-agent)
- [Modify request headers for one website](https://headeroverride.com/guides/modify-request-headers)
- [Modify response headers](https://headeroverride.com/guides/modify-response-headers)
- [Set a cookie and verify its value](https://headeroverride.com/guides/modify-cookies)
- [Switch between development and QA header profiles](https://headeroverride.com/guides/debug-with-header-profiles)

## Where are my rules stored?

Header Override saves rules and profiles in your browser’s local extension storage. When a request matches a rule, the destination receives the request headers or cookies you configured. The extension has no analytics and sends no rules or browsing activity to the developer. [Privacy policy](https://headeroverride.com/privacy)

## Can I use Header Override as a ModHeader alternative?

Yes. If you use ModHeader to change request headers, response headers, or cookies on specific URLs, Header Override supports those tasks in Chrome, Firefox, and Edge. [Compare Header Override with ModHeader](https://headeroverride.com/modheader-alternative)

## Rule options

- **Headers** lets you modify request and response headers separately.
- **Cookies** lets you configure outgoing `Cookie` headers and incoming `Set-Cookie` headers.
- **URL filter** scopes a rule to any website, a URL pattern with wildcards, or a regular expression using RE2 syntax.
- **Comment** adds an optional note to a rule.

## Repository layout

```text
extension/      Browser extension manifests, icons, and modular source
  src/shared/   Pure rules, profiles, storage schema, and DNR compilation
  src/platform/ Browser API adapters
  src/background/ Background synchronization and badge entry point
  src/popup/    Popup state, persistence, profile transfer, and views
tests/unit/     Fast tests for pure model and state modules
tests/e2e/      Playwright browser-extension tests
assets/         Store and product assets
docs/           README screenshot and privacy policy
scripts/        Release packaging and screenshot helpers
dist/           Ignored local release packages
```

The public website is maintained in a separate repository so this repository can stay focused on the browser extension.

## Load the extension for local testing

1. Run `npm run build`.
2. Open your browser's extensions page.
3. Enable **Developer mode**.
4. Click **Load unpacked**.
5. Select the `extension/` folder.

The generated `extension/build/` directory contains browser-compatible bundles and is intentionally ignored by Git. Edit files under `extension/src/`, then rebuild.

## Development

Use Node.js 22.12 or newer, then install dependencies:

```sh
npm ci
```

Run the end-to-end test suite:

```sh
npm run test:e2e
```

Run the end-to-end tests in Playwright debug mode:

```sh
npm run test:e2e -- --debug
```

Run the unit and end-to-end suites together:

```sh
npm test
```

Tests run in headed mode by default. To run them headlessly, pass `--headless`:

```sh
npm run test:e2e -- --headless
```

Run the suite against the latest available Chrome for Testing Stable, Beta, or Dev:

```sh
npm run test:e2e:stable
npm run test:e2e:beta
npm run test:e2e:dev
```

Pass `--headless` after `--` to run any channel without a visible browser, for
example `npm run test:e2e:stable -- --headless`.

Each command builds the extension, resolves the latest available version for the
selected channel, downloads it into `.cache/browsers` if needed, and runs Playwright
with that executable. The version and executable path are printed before the tests.
An internet connection is needed to resolve the channel on each run; existing
downloads are reused. These tests open a visible browser, like the default suite.
Chrome for Testing supports the unpacked-extension flags used by this harness.

The latest Stable, Beta, and Dev versions are resolved from Chrome for Testing's
[`last-known-good-versions.json`](https://googlechromelabs.github.io/chrome-for-testing/last-known-good-versions.json)
metadata. Browser archives are then downloaded from Google's public storage using
the pattern `https://storage.googleapis.com/chrome-for-testing-public/<version>/<platform>/chrome-<platform>.zip`
and extracted into `.cache/browsers/chrome/<platform>-<version>`.

Pass Playwright arguments after `--`, for example:

```sh
npm run test:e2e:beta -- tests/e2e/theme.spec.ts
npm run test:e2e:dev -- --grep "request header overrides"
```

To reuse a specific downloaded browser without resolving or downloading a channel:

```sh
E2E_BROWSER_EXECUTABLE="/absolute/path/to/chrome" npm run test:e2e
```

`E2E_BROWSER_EXECUTABLE` takes precedence over `E2E_BROWSER_CHANNEL`. The default
`npm run test:e2e` command continues to use Playwright's bundled browser when both
variables are unset.

## Packaging

Create release packages for Chrome, Edge, and Firefox:

```sh
npm run package:extension
```

Create a package for one browser:

```sh
npm run package:extension:chrome
npm run package:extension:edge
npm run package:extension:firefox
```

Packages are written to the ignored `dist/` directory.

## Store Assets

Generate screenshots and promotional assets from the real extension UI:

```sh
npm run screenshots:generated
```

## License

Header Override's source code is licensed under the [MIT License](LICENSE).

The Header Override name, logo, and branding assets in `extension/icons/` are
not licensed under the MIT License. All rights to those branding elements are
reserved.
