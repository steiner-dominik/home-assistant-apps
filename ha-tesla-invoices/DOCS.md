# Home Assistant App: Tesla Invoices

> ⚠️ **This is an independent community project. It is not affiliated with,
> endorsed by, or supported by Tesla, Inc. in any way.**

## Installation

1. Add this app repository to Home Assistant:

   [![Open app repo on your Home Assistant instance][repo-btn]][repo-link]

   or add `https://github.com/steiner-dominik/home-assistant-apps` manually under
   **Settings → Apps → App Store → ⋮ → Repositories**.

2. Install the "Tesla Invoices" app.
3. **Start the app** — no configuration required.
4. Open the app's web UI (**Open Web UI**) and click **Connect Tesla
   account**. You sign in on Tesla's own website; only the resulting token is
   stored, and the first sync starts automatically.

[repo-link]: https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Fsteiner-dominik%2Fhome-assistant-apps
[repo-btn]: https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg

## Signing in

The app needs access to your Tesla account to download invoices. The easiest
way is to **Connect Tesla account** in the dashboard:

- You are sent to Tesla's own login page (this app never sees your password).
- You may be asked to solve a security check — that is Tesla's, not the app's.
- After signing in, the browser tries to open the Tesla app and shows an error
  or an empty page instead — that is expected. Copy the full web address from
  the address bar (it starts with `tesla://auth/callback`) and paste it back
  into the app; it exchanges it for a token, stores the token in the app's
  private `/data` directory, and starts syncing.

> 🔒 **The stored token grants access to your Tesla account** — keep backups of
> `/data` private. Access tokens are obtained from the refresh token
> automatically, renewed before they expire, and stored alongside it.

Prefer to bring your own token? You can still set the optional `refresh_token`
option below (e.g. one generated with
[tesla_auth](https://github.com/adriankumpf/tesla_auth) or the iOS
[Auth app for Tesla](https://apps.apple.com/us/app/auth-app-for-tesla/id1552058613));
a token obtained via the in-app login always takes precedence once present.

**Several Tesla accounts** (e.g. yours and your partner's) can be connected to
one instance: use *Maintenance → Add another Tesla account* in the dashboard.
Every account syncs into the same dashboard, and an account filter appears as
soon as there is more than one. With *Email recipient* there, an account's
invoices are emailed to its own address. The `refresh_token` option only ever applies
to the main account; added accounts keep their tokens in `/data` too.

## Configuration

All options are **optional** — the app runs and you sign in from the dashboard.

```yaml
refresh_token: ""
polling_interval: 60
default_currency: ""
enable_email_export: false
enable_charging_invoice: true
enable_subscription_invoice: true
publish_entities: true
entity_prefix: tesla_invoices
email:
  from: you@example.org          # yours, not these examples
  to: accounting@example.org
  mailserver: smtp.example.org
  port: 587
  user: ""
  password: ""
  security: auto
```

### Option: `refresh_token` (optional)

An optional Tesla refresh token. Usually you don't set this — use **Connect
Tesla account** in the dashboard instead. If you do provide one, it pre-fills
the credential; access tokens are then obtained from it automatically, renewed
before they expire, and stored in the app's private `/data` directory.

> ℹ️ Earlier versions also had an `access_token` option; it was never needed
> and has been removed. If the app reports an invalid `access_token` option
> after updating, remove that line from the configuration
> (*Configuration → three-dot menu → Edit in YAML*).
>
> The [standalone Docker deployment](https://github.com/steiner-dominik/tesla-invoices)
> still accepts an access token as an alternative for users who prefer not to
> store a long-lived credential.

### Option: `polling_interval`

How often (in minutes, 1-1440) the app checks for new invoices. Default: 60;
more often gains nothing, because Tesla issues invoices hours after charging.

### Option: `default_currency`

Three-letter currency code (e.g. `EUR`, `USD`) that the dashboard prefers when
invoices exist in several currencies. Leave empty (default) to auto-detect the
currency carrying the largest share of the cost. Costs are **never converted**
between currencies — the dashboard shows per-currency totals instead.

### Option: `enable_email_export`

Set to `true` to send every newly downloaded invoice as an email attachment.
Each invoice is sent exactly once; the sent state is stored in the invoice's
metadata file. The email contains a summary of the invoice (date, type,
vehicle, amount) in the body.

To avoid flooding your inbox, the export never sends a backlog:

- Invoices synced **while the export was disabled** are marked as *skipped* —
  enabling the export later only emails invoices that are new from that
  point on.
- A manual **Sync all history** does not email each found invoice either,
  unless you explicitly answer yes when asked while starting it (the default
  is no); otherwise the found invoices are marked as *skipped*.
- Skipped invoices can be sent at any time via **Maintenance → Email
  backlog**, combined into a few emails (batched by size) instead of one
  mail per invoice.

### Option: `enable_charging_invoice`

Set to `true` (default) to download charging (Supercharging) invoices. Disable
it if you only want subscription invoices.

### Option: `enable_subscription_invoice`

Set to `true` (default) to also download subscription invoices (Premium
Connectivity, and FSD / TAD). FSD bought once is not covered.

> ℹ️ Disabling **both** invoice types is allowed and pauses all downloads:
> syncs then only verify the Tesla connection (keeping the token fresh), and
> the dashboard shows a banner that nothing will be downloaded. Re-enable at
> least one type to resume.

### Options: `publish_entities`, `entity_prefix`

Whether the app creates Home Assistant sensors (default: yes), and how their
names start. See [Sensors](#sensors).

### Option: `debug_mode` (optional)

Off by default. Switch it on when you are asked for a report in a GitHub issue:

1. In **Configuration**, turn on **Show unused optional configuration options**,
   enable **Debug mode**, save, and restart the app.
2. Open the web UI, go to **Maintenance** and scroll to the bottom. Click the
   check you were asked for.
3. Click **Copy report** and paste it into the issue.
4. Switch debug mode off again.

The checks only read. A report describes the structure of what Tesla answers
(field names, types, counts, product codes, currencies and countries) and is
built to leave out names, VINs, addresses, places, dates and amounts. Still, look
through it before you post it.

### Option: `email` (required if `enable_email_export` is set)

Dictionary of email server settings:

- `from`: sender address
- `to`: recipient address. Each Tesla account can have its own instead, or
  several separated by commas: **Maintenance → Email recipient** in the web UI
- `mailserver`: mail server IP or FQDN
- `port`: SMTP port, 587 by default
- `security`: `auto` (default) uses TLS on port 465 and STARTTLS on every other
  port; `starttls` and `tls` force one of them; `none` sends without encryption
  and is only meant for a mail relay in your own network
- `user`: username to authenticate with the mail server (leave empty for no login)
- `password`: password to authenticate with the mail server

**Maintenance → Send test email** in the web UI checks these settings without
waiting for an invoice.

#### Example: Gmail

Gmail requires an **App Password** — your normal account password will not
work. Enable 2-step verification, then create one at
<https://myaccount.google.com/apppasswords>.

```yaml
enable_email_export: true
email:
  from: yourname@gmail.com
  to: recipient@example.com
  mailserver: smtp.gmail.com
  port: 587
  user: yourname@gmail.com
  password: "abcd efgh ijkl mnop"  # 16-character app password
```

With the SMTP settings configured you can also send individual invoices
manually via the **Email** button in the dashboard, even when
`enable_email_export` is `false`. The button asks for the recipient,
pre-filled with `email.to` — manual sends only require `mailserver` and
`from` to be configured.

## Sensors

The app writes these straight to Home Assistant; no MQTT broker is needed. They
are refreshed after every sync and every 10 minutes, so they come back shortly
after Home Assistant restarts.

| Entity | Meaning |
|---|---|
| `sensor.tesla_invoices_cost_this_month` | Cost of this month's invoices in your main currency. Other currencies are in the attribute `cost_by_currency`, never converted |
| `sensor.tesla_invoices_energy_this_month` | Energy charged this month in kWh, with the number of sessions as `charging_sessions` |
| `sensor.tesla_invoices_last_charge_cost` | Cost of the last charging session in its own currency; date, vehicle, location and energy are attributes. `reported_by_car` is true if only the car knows about it |
| `sensor.tesla_invoices_last_sync` | Time of the last successful sync; `result` says what went wrong, if anything |
| `binary_sensor.tesla_invoices_login` | On while Tesla accepts the login of every connected account; the attribute `accounts` lists them |

They cover charging that **Tesla bills**, and free Supercharger sessions. Charging
at home is not included.

If the Tesla login expires you already get a notification. To be told on your
phone as well, create an automation (**Settings → Automations & scenes**):

```yaml
alias: Tesla login expired
triggers:
  - trigger: state
    entity_id: binary_sensor.tesla_invoices_login
    from: "on"
    to: "off"
    for: "00:10:00"
actions:
  - action: notify.notify
    data:
      message: Tesla Invoices needs a new Tesla login.
mode: single
```

## Charging someone else pays for

If your company gets the invoices, e.g. through Tesla's fleet billing, Tesla lists
neither the sessions nor the invoices in your account. The app then saves what the
car reports about its last paid charge: date, cost and price per kWh. The energy is
estimated from these, and there is no location and no PDF.

Tesla only passes on the *last* charge. Sessions from before you installed the app
cannot be added, and one is missed if you charge twice between two syncs
(`polling_interval`). If an invoice appears later, it replaces the entry.

## Usage

- The app checks for new invoices of the current and previous month on every
  polling interval.
- Timestamps in the log and the month boundaries of the sync window
  automatically use the **time zone configured in Home Assistant** — no
  setup needed.
- If the Tesla login stops working, or syncing keeps failing for a day, the app
  shows a **Home Assistant notification**. It disappears once syncing works again.
- The web UI is only reachable through Home Assistant (ingress), which takes
  care of the login. Other apps on the internal network are refused.
- Open the app's **web UI** (ingress) to see the analytics dashboard with
  monthly energy/cost charts, a comparison with the year before, cost per
  location, the average price per kWh and heatmaps of when you charge. The
  **Invoices** tab lists every invoice to filter, search, view or download
  the PDFs, and export what the filters show as CSV (ready for Excel) or ZIP.
- The dashboard follows your system's light/dark appearance automatically;
  the **Auto / Light / Dark** switch in the top-right corner overrides it.
- The dashboard is available in **English and German** and defaults to the
  language configured in Home Assistant — the **EN / DE** switch in the
  top-right corner overrides it (remembered per browser).
- All timestamps are shown as `YYYY-MM-DD HH:MM` (24-hour clock) with the
  time zone.
- To download your **complete invoice history**, click **"Sync all history"**
  on the **Maintenance** tab. A specific month can also be fetched via the
  API: `POST api/sync?month=2025-11` (relative to the ingress URL; also
  `all`, `recent`, `cur`, `prev`). API calls that change state (`POST`/`DELETE`) must
  send an `X-Requested-With` header (any value) — requests without it are
  rejected to block cross-site request forgery.
- The refresh token (and the automatically obtained access token) are stored
  inside `/data/` in the container. The token from the app options is only
  used when it is newer than the stored one. To switch to a different Tesla
  account, simply configure a freshly generated refresh token — being newer,
  it wins over the stored one automatically.

## Support the project

If this app is useful to you, you can support its development via
[GitHub Sponsors](https://github.com/sponsors/steiner-dominik),
[Ko-fi](https://ko-fi.com/dominik_steiner), or
[Buy Me a Coffee](https://buymeacoffee.com/dominik.st).

## Disclaimer

**This project is not affiliated with, endorsed by, sponsored by, or in any
way officially connected to Tesla, Inc.** or any of its subsidiaries. All
product names, trademarks and registered trademarks are property of their
respective owners. This software is provided "as is" and without any
warranty; use at your own risk.
