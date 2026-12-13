# Cloudflare Turnstile (`--cf-cookie` and `--user-agent`)

ModDB sometimes puts its pages behind a Cloudflare check: a **"Just a moment..."** or **"Verify you are human"** page. A browser can pass it, but the CLI can't, so `full-install`, `update apply` or `anomaly install` fails with:

```
Install failed! Cloudflare challenge detected when retrieving: https://www.moddb.com/addons/start/223408/all
```

To get past it, pass the check in your own browser, then give the CLI that browser's **clearance cookie** (`cf_clearance`) and **User-Agent**. The CLI sends its ModDB requests as that browser, so Cloudflare lets them through.

## Requirements

- **Chrome, Firefox or Safari.** Other Chromium browsers (Edge, Brave, Opera, …) usually work too. Firefox needs version 1.49.0 or later of the CLI.
- **The same computer and network.** Cloudflare only accepts the cookie from the IP address that passed the check. If you use a VPN, have it on (or off) for both the browser and the CLI.
- **Do it right before the install.** The cookie expires after a while. If the install fails partway through, get a new one and resume.

## 1. Pass the check in your browser

Open the URL from the error message, for example `https://www.moddb.com/addons/start/223408/all`, in Chrome, Firefox or Safari. Complete the check if one appears. It's fine if the download page or a download starts afterwards.

## 2. Copy the cookie and User-Agent

Both values come from your browser's developer tools, with the ModDB tab open.

### Chrome

1. Open the developer tools: `F12` on Windows and Linux, `⌥⌘I` on macOS.
2. **User-Agent:** open the **Console** tab and run the following. It copies the User-Agent to your clipboard; paste it somewhere for later.
   ```js
   copy(navigator.userAgent)
   ```

   ![Chrome's Console tab after running copy(navigator.userAgent)](images/chrome-console-user-agent.png)
3. **Cookie:** open the **Application** tab, then **Storage → Cookies → https://www.moddb.com**. Select the `cf_clearance` row. Its full value appears in the **Cookie Value** panel below the table; select it there and copy it. (The values are hidden in this screenshot. Yours will show the real ones.)

   ![Chrome's Application tab with the cf_clearance cookie of www.moddb.com selected](images/chrome-application-cf-clearance.png)

### Firefox

1. Open the developer tools: `F12` on Windows and Linux, `⌥⌘I` on macOS.
2. **User-Agent:** in the **Console** tab, run `copy(navigator.userAgent)`. If Firefox won't let you paste into the console, type `allow pasting` and press Enter first, or type the command by hand.
3. **Cookie:** open the **Storage** tab, then **Cookies → https://www.moddb.com**. Double-click the **Value** of `cf_clearance`, select all of it and copy it. It's also shown in full in the panel on the right when you select the row.

### Safari

1. Turn on the developer tools once: **Safari → Settings → Advanced → Show features for web developers**.
2. Open them with **Develop → Show Web Inspector** (`⌥⌘I`).
3. **User-Agent:** in the **Console** tab, run `copy(navigator.userAgent)`, or copy the text it prints for `navigator.userAgent` without the quotes.
4. **Cookie:** open the **Storage** tab, then **Cookies → www.moddb.com**. Copy the **Value** of `cf_clearance`.

> You can also copy both from a request in the **Network** tab (reload the page, select the first request, look under **Request Headers**), or with **Copy → Copy as cURL**. Use the `user-agent` header, and the `cf_clearance=...` part of the `cookie` header. You only need `cf_clearance`, not the other cookies.

## 3. Run the CLI with them

Pass them with `--cf-cookie` and `--user-agent`. Quote both, since the User-Agent has spaces and semicolons. The cookie can be just the value, or `cf_clearance=<value>`.

```bash
stalker-gamma full-install --resume \
  --user-agent 'Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/158.0.0.0 Safari/537.36' \
  --cf-cookie 'cf_clearance=<value>'
```

Use `--resume` to continue the install that failed (see [Advanced](Advanced#resume-a-failed-install)). `update apply` and `anomaly install` take the same options.

### Or set environment variables

When `--cf-cookie` and `--user-agent` aren't given, the CLI reads `STALKER_GAMMA_CF_COOKIE` and `STALKER_GAMMA_USER_AGENT`. This is handier when you run several commands, and it keeps the cookie out of the command's arguments, which other programs on your computer can see.

**macOS and Linux (bash, zsh):**

```bash
export STALKER_GAMMA_USER_AGENT='<user agent>'
export STALKER_GAMMA_CF_COOKIE='cf_clearance=<value>'
stalker-gamma full-install --resume
```

**fish:**

```fish
set -x STALKER_GAMMA_USER_AGENT '<user agent>'
set -x STALKER_GAMMA_CF_COOKIE 'cf_clearance=<value>'
stalker-gamma full-install --resume
```

**Windows (PowerShell):**

```powershell
$env:STALKER_GAMMA_USER_AGENT = '<user agent>'
$env:STALKER_GAMMA_CF_COOKIE = 'cf_clearance=<value>'
stalker-gamma full-install --resume
```

They last until you close the terminal. Options given on the command line take priority over them.

## What you'll see

The first line of the output confirms the cookie is used, and names the browser the CLI imitates:

```
Sending ModDB requests with your browser's Cloudflare clearance, impersonating chrome152_macos
```

The CLI can only imitate certain browser versions. If yours is newer, or the closest one is for another operating system, it warns you:

```
The nearest browser that can be impersonated is Chrome 152 on macOS, not your Chrome 158 on macOS. Cloudflare usually still accepts the clearance. If it doesn't, pass the challenge in Firefox or Safari instead.
```

That's usually fine. Only act on it if Cloudflare rejects the cookie. For Firefox, only the version matters: it looks the same to Cloudflare on every operating system.

## Troubleshooting

| Message | Fix |
| --- | --- |
| `Cloudflare rejected the clearance from your browser, or it has expired.` | Pass the check again and copy the new `cf_clearance`. Make sure the browser and the CLI are on the same network, VPN included, and the User-Agent is from the same browser as the cookie. If it keeps happening, try another browser (Chrome, Firefox or Safari). |
| The check comes back partway through a long install | Get a new cookie and rerun with `--resume`. Lowering [Download Threads](Advanced#download-threads), e.g. `--download-threads 1`, makes it less likely. |
| `--cf-cookie and --user-agent must be given together` | Give both, from the same browser. Check that an environment variable isn't supplying only one of them. |
| `Firefox can't be impersonated` | Update the CLI to 1.49.0 or later, or use Chrome or Safari. |
| `The User-Agent isn't from a browser that can be impersonated` | Copy the User-Agent from Chrome, Firefox or Safari on a computer, not a phone. |
| `can't be used with --stalker-gamma-server-url` | Use one or the other. The [Stalker GAMMA Server](Stalker-GAMMA-Server) passes the check with its own browser. |

## Keep the cookie private

`cf_clearance` works like a short-lived login for ModDB. It only works from your IP address with your User-Agent, and it expires, but don't post it publicly. The CLI never writes it to its logs, so you can share your logs in a bug report.

## Other options

See [Cloudflare: Choose an Option](Cloudflare-Options) for a comparison.

- The [Stalker GAMMA Server](Stalker-GAMMA-Server) passes the check automatically in a browser running in Docker (experimental).
- An [Offline Install](Offline-Install) installs from a cache archive and doesn't contact ModDB at all.
- Connecting through a VPN in another country sometimes avoids the check altogether.
