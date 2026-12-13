# Getting Past Cloudflare: Choose an Option

ModDB sometimes puts its pages behind a Cloudflare check: a **"Just a moment..."** or **"Verify you are human"** page. A browser can pass it, but the CLI can't on its own, so `full-install`, `update apply` or `anomaly install` fails with:

```
Install failed! Cloudflare challenge detected when retrieving: https://www.moddb.com/addons/start/223408/all
```

Try a VPN first. If that doesn't help, there are three ways around it. Pick the one that suits you.

| | [Cloudflare Turnstile](Cloudflare-Turnstile) | [Stalker GAMMA Server](Stalker-GAMMA-Server) | [Offline Install](Offline-Install) |
| --- | --- | --- | --- |
| **How it works** | You pass the check in your browser, then give the CLI its cookie and User-Agent | A local server passes the check for you in a headless browser | Installs from a cache archive, so ModDB isn't contacted at all |
| **You need** | Chrome, Firefox or Safari on the same computer and network | Docker | A ~45 GB download and about 90 GB of free space |
| **Effort** | A few minutes of copying from the browser's developer tools | Start the server, add one option | Download and point the CLI at the archive |
| **Automatic** | No. The cookie expires, so a long install may need a new one | Yes | Yes |
| **Commands** | `full-install`, `update apply`, `anomaly install` | `full-install`, `update apply` | `full-install` only |
| **Up to date** | Yes | Yes | No. The archive is a snapshot and may be older than the current GAMMA release |
| **Status** | Stable | Experimental | Stable |

## Which one should I use?

- **Try a VPN first.** Connecting through a VPN in another country sometimes avoids the check altogether. If you already have one, it's the quickest thing to try: connect, then rerun the command with `--resume`.
- **If that doesn't work, try [Cloudflare Turnstile](Cloudflare-Turnstile).** It needs nothing but a browser you already have, and works with every command that downloads from ModDB. If you keep the VPN on, keep it on in the browser too.
- **Use the [Stalker GAMMA Server](Stalker-GAMMA-Server)** if you have Docker, or the check keeps coming back during a long install and you're tired of copying new cookies. It's experimental.
- **Use an [Offline Install](Offline-Install)** if none of the above works for you, or you'd rather download one big archive than each addon separately. Afterwards, `update check` and `update apply` contact ModDB again, so you may need one of the other two options to catch up to the latest GAMMA.

The cookie and the server can't be combined: `--cf-cookie` can't be used with `--stalker-gamma-server-url`.

## After it fails partway

Whichever option you pick, you don't have to start over. Rerun the command with `--resume` and addons that already finished are skipped (see [Advanced](Advanced#resume-a-failed-install)):

```bash
stalker-gamma full-install --resume
```

## Other tips

- **If the failing URL is the Anomaly download** (`https://www.moddb.com/downloads/start/277404`), add `--use-anomaly-mirror` to get Anomaly from the faith-beam.com mirror instead of ModDB. See [Anomaly Mirror](Anomaly-Mirror).
- **Lowering [Download Threads](Advanced#download-threads)**, e.g. `--download-threads 1`, makes the check less likely to come back partway through an install.
- **`ModDb temporarily blocked you. Try again in 1 hour.`** isn't a Cloudflare check. ModDB rate-limited your IP: wait an hour, then rerun with `--resume`.
