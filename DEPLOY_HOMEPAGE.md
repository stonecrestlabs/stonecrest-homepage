# Hosting the StoneCreek Labs LLC homepage

This folder is a static site (no build step, no server code):

| File | Purpose |
|---|---|
| `index.html` | The homepage |
| `styles.css` | Styles |
| `CNAME` | Tells GitHub Pages to serve the site at `stonecreeklab.com` (ignored by Railway) |
| `DEPLOY_HOMEPAGE.md` | This guide |

Target layout:

- **`stonecreeklab.com`** (and `www.stonecreeklab.com`) = this company homepage
- **`ledger.stonecreeklab.com`** = the StoneCreek Ledger app, running on Railway

The domain stays registered at GoDaddy; you only change DNS records there.

> **Contact email:** the site shows `contact@stonecreeklab.com`. This is a placeholder.
> Once domain email is set up (GoDaddy email, Google Workspace, Microsoft 365, or free
> email forwarding), either point `contact@` at your inbox or change the address in
> `index.html` (search for `contact@stonecreeklab.com`).

---

## Part 1: Put the homepage online

Pick **Option A (GitHub Pages, free)** or **Option B (Railway)**. GitHub Pages is
recommended for the homepage: it is free, and GoDaddy can point the bare
`stonecreeklab.com` root straight at it with ordinary A records.

### Option A: GitHub Pages (free)

1. On GitHub, create a new repository, e.g. `stonecreek-homepage`.
   - Public repos get free Pages. Private repos need GitHub Pro/Team for Pages.
2. Upload the **contents** of this folder (`index.html`, `styles.css`, `CNAME`,
   `DEPLOY_HOMEPAGE.md`) so `index.html` is at the top level of the repo, then commit.
3. Repo **Settings -> Pages**:
   - **Build and deployment -> Source:** Deploy from a branch
   - **Branch:** `main`, folder `/ (root)` -> **Save**
4. After a minute, the site is live at `https://<your-username>.github.io/stonecreek-homepage/`.
5. Still under **Settings -> Pages -> Custom domain**, enter `stonecreeklab.com` and
   click **Save**. (The `CNAME` file already in the repo sets this too.)
6. Add the GoDaddy DNS records in Part 2, wait for the DNS check to pass, then tick
   **Enforce HTTPS**.

### Option B: Railway

1. Push this folder to a GitHub repository (it can be its own repo, separate from the ledger).
2. Add a static web server so Railway has something to run. Create a file named
   `package.json` in the repo root:
   ```json
   {
     "name": "stonecreek-homepage",
     "private": true,
     "scripts": { "start": "serve -s . -l $PORT" },
     "dependencies": { "serve": "^14.2.0" }
   }
   ```
3. Railway -> **New Project -> Deploy from GitHub repo** -> pick the homepage repo.
   (Use a separate service, not the ledger service.)
4. Service -> **Settings -> Networking -> + Custom Domain** -> enter
   `www.stonecreeklab.com`. Railway shows a **CNAME** target (like
   `xxxx.up.railway.app`) and a **TXT** verification record. Add both in GoDaddy.
5. Railway's apex note: Railway needs CNAME flattening / ALIAS at the root, which
   GoDaddy DNS does not offer for `@`. So for the bare `stonecreeklab.com`, use
   GoDaddy **Domain Forwarding** to `https://www.stonecreeklab.com` (see Part 2).

---

## Part 2: GoDaddy DNS records

In GoDaddy: **My Products -> Domains -> stonecreeklab.com -> DNS -> Manage DNS**.

First delete any default records that conflict: a parked **A @** record pointing to
GoDaddy's parking page, and any existing **CNAME www** record.

### 2a. Homepage on `stonecreeklab.com`

**If you used Option A (GitHub Pages):**

| Type | Name | Value | TTL |
|---|---|---|---|
| A | @ | 185.199.108.153 | 1 hour |
| A | @ | 185.199.109.153 | 1 hour |
| A | @ | 185.199.110.153 | 1 hour |
| A | @ | 185.199.111.153 | 1 hour |
| CNAME | www | `<your-username>.github.io` | 1 hour |

Optional IPv6 (AAAA, name `@`): `2606:50c0:8000::153`, `2606:50c0:8001::153`,
`2606:50c0:8002::153`, `2606:50c0:8003::153`.

With this setup, `www.stonecreeklab.com` automatically redirects to
`stonecreeklab.com` once GitHub finishes its check.

**If you used Option B (Railway):**

| Type | Name | Value |
|---|---|---|
| CNAME | www | the `xxxx.up.railway.app` target Railway shows |
| TXT | the host Railway shows (e.g. `_railway.www`) | the verification value Railway shows |

Then **Domain Settings -> Forwarding -> Add Forwarding**: forward
`stonecreeklab.com` to `https://www.stonecreeklab.com`, type **Permanent (301)**,
forward only.

### 2b. Ledger app on `ledger.stonecreeklab.com` (Railway)

1. In Railway, open the **ledger** service -> **Settings -> Networking -> + Custom Domain**
   -> enter `ledger.stonecreeklab.com`.
2. Railway shows two records. Add **both** in GoDaddy:

| Type | Name | Value |
|---|---|---|
| CNAME | ledger | the `xxxx.up.railway.app` target Railway shows |
| TXT | the host Railway shows (e.g. `_railway.ledger`) | the verification value Railway shows |

If the TXT record is missing, the ledger subdomain can return a 404 even after the
CNAME resolves.

### 2c. Check

DNS changes usually take a few minutes, sometimes up to an hour. Then open:

- `https://stonecreeklab.com` -> this homepage
- `https://www.stonecreeklab.com` -> this homepage
- `https://ledger.stonecreeklab.com` -> StoneCreek Ledger, and the homepage's
  **Launch Ledger** button should land there.

Optional command-line checks (PowerShell):

```powershell
Resolve-DnsName stonecreeklab.com -Type A
Resolve-DnsName www.stonecreeklab.com -Type CNAME
Resolve-DnsName ledger.stonecreeklab.com -Type CNAME
```

---

## Note for the ledger app

Citizen ID card and vote QR codes generated by StoneCreek Ledger currently link to
`https://ledger.stonecreeklab.com/verify?id=...` and `https://ledger.stonecreeklab.com/vote?id=...`.
Once the homepage lives on `stonecreeklab.com`, those links will reach the homepage
instead of the app unless the ledger code is changed to use
`https://ledger.stonecreeklab.com/...` (or the app serves `/verify` and `/vote`).
