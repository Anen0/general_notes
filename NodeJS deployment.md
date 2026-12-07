# Next.js Deployment Guide (Sanrem / VPS)

> this is converstion with ***Cursor AI***, based on deploying the SanRem webpage built using `NextJS`, hosted in a `Vultr VPS`, added a domain name from `GoDaddy` and encrypted with `Cloudflare`


Based on deploying this Next.js app locally (WSL2) and on Vultr Ubuntu, with Nginx + Cloudflare.

- **App:** Next.js (`sanrem-web`)
- **VPS IP:** `207.148.125.55`
- **App port (PM2 / Next):** `8919`
- **App directory on VPS:** `~/sanrem_page`
- **Domain example:** `sanrem.com.ph` / `www.sanrem.com.ph`
- **DNS / SSL edge:** Cloudflare (nameservers from GoDaddy)
- **Reverse proxy:** Nginx → `127.0.0.1:8919`

---

## Architecture (multi-site VPS)

- Visitors use the **domain** (ports **80/443**), not `:8919` in the browser.
- Flow:
  - User → `https://sanrem.com.ph`
  - Cloudflare (DNS + edge HTTPS)
  - VPS `207.148.125.55:80` / `:443` (Nginx)
  - `127.0.0.1:8919` (Next.js via PM2)

- Other websites on the same VPS:
  - Each app gets its own folder + local port (e.g. `8920`, `8921`)
  - Each domain gets its own Nginx `server_name` → that port
- Do **not** expose app ports publicly if Nginx proxies them; open **22**, **80**, **443**.

---

## Part 1 — Run locally on WSL2

### Prerequisites

- Use **WSL2** (Ubuntu) for Node
- Prefer the **Linux filesystem** (e.g. `~/projects/...`), not `/mnt/h/...` (Windows mounts cause slow installs and native module / `EACCES` issues).
- Use **Node 22 LTS** (avoid bleeding-edge Node 26 for this stack).
- Correct command is `npm run dev` (not `node run dev`).

### First-time local install

- Copy/clone the project into WSL home, e.g. `~/projects/sanrem_shipbuilding_web`
- From the project folder:
  - `rm -rf node_modules .next`
  - `npm install`
  - `npm run dev`
- Open: `http://localhost:3000`

---

## Part 2 — Practice PM2 locally (before VPS)

### Install PM2

- `npm install -g pm2`
- Check: `pm2 -v`

### Production-like local run on port 8919

- In the project folder:
  - `npm run build`
  - `PORT=8919 pm2 start npm --name "sanrem" -- start`
- Open: `http://localhost:8919`
- Useful commands:
  - `pm2 status`
  - `pm2 logs sanrem`
  - `pm2 restart sanrem`
  - `pm2 stop sanrem`
  - `pm2 delete sanrem`

- After code changes:
  - `npm run build`
  - `pm2 restart sanrem`
- Optional: set `"start": "next start -p 8919"` in `package.json` so port is fixed in the script

---

## Part 3 — VPS base setup (Vultr / Ubuntu)

### Server info

- Provider: Vultr VPS
- Public IP: **`207.148.125.55`**
- App path: **`~/sanrem_page`**
- App listen port: **`8919`**

### Install packages

- Update system:
  - `sudo apt update && sudo apt upgrade -y`

- Install Nginx (if not already):
  - `sudo apt install -y nginx`

- Install Node 22:
  - `curl -fsSL https://deb.nodesource.com/setup_22.x | sudo -E bash -`
  - `sudo apt install -y nodejs`
  - Check: `node -v` / `npm -v`

- Install PM2:
  - `sudo npm install -g pm2`
  
- Firewall (if UFW enabled):
  - `sudo ufw allow OpenSSH`
  - `sudo ufw allow 80/tcp`
  - `sudo ufw allow 443/tcp`
  - `sudo ufw enable`

- Vultr firewall (if used): allow inbound **TCP 22, 80, 443** (not 8919)

---

## Part 4 — Deploy the Next.js app on the VPS

### Place files

- Put the project in `~/sanrem_page` so that `~/sanrem_page/package.json` exists
- Upload via git clone, `scp`, or SFTP

### Install, build, start

- `cd ~/sanrem_page`
- `npm install`
- `npm run build`
- `PORT=8919 pm2 start npm --name "sanrem_page" -- start`
- `pm2 status`
- `pm2 save`
- Enable startup on reboot:
  - `pm2 startup`
  - Run the command PM2 prints

### Verify app locally on the VPS (before domain)

- `curl -I http://127.0.0.1:8919`
- Expect `HTTP/1.1 200` (or similar success)
- If this fails, fix PM2/Next first (`pm2 logs sanrem_page`)

---

## Part 5 — Nginx reverse proxy (IP test first)

### Goal before DNS

- Browser → `http://207.148.125.55` → Nginx `:80` → `127.0.0.1:8919`

### Example site config

- File: `/etc/nginx/sites-available/sanrem_page`
- For domain (production):

```nginx
server {
    listen 80;
    listen [::]:80;

    server_name sanrem.com.ph www.sanrem.com.ph;

    location / {
        proxy_pass http://127.0.0.1:8919;

        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_cache_bypass $http_upgrade;
    }
}
```

-   Enable + reload:

    -   `sudo ln -sf /etc/nginx/sites-available/jamerson /etc/nginx/sites-enabled/sanrem_page`
    -   Disable default site if it conflicts: `sudo rm -f /etc/nginx/sites-enabled/default`
    -   `sudo nginx -t`
    -   `sudo systemctl reload nginx`
-   Test from PC: http://207.148.125.55

-   Confirm listeners:
    -   `sudo ss -tlnp | grep -E ':80|:443|:8919'`
    -   Expect Nginx on 80, Next on 8919

### Multi-site pattern
-    Site A: server_name sanrem.com.ph → proxy_pass http://127.0.0.1:8919
-    Site B: server_name otherdomain.com → proxy_pass http://127.0.0.1:8920
-    One Nginx server block per domain; separate PM2 process per app


---

## Part 6 — Point domain via GoDaddy → Cloudflare

### Cloudflare DNS
-   Add site in Cloudflare (Free plan is fine)
-   DNS records:
    -   A `@` → `207.148.125.55` → Proxied (orange cloud)
    -   A `www` → `207.148.125.55` → Proxied (or CNAME `www` → root)
-   Remove old A/CNAME records that point elsewhere for `@` / `www`

### GoDaddy nameservers
-   In Cloudflare, copy the assigned nameservers
-   In GoDaddy → domain → Nameservers → replace with Cloudflare’s nameservers
-   Wait until Cloudflare status is Active (can take 30 minutes to hours)

### Important Cloudflare behavior
-   Proxied traffic hits the VPS on 80/443 only
-   Cloudflare does not connect to origin port 8919
-   “Domain → `:8919`” is handled by Nginx on the VPS

---

## Part 7 — HTTPS (Cloudflare) and Error 521

### What Error 521 means
-   Cloudflare reached `207.148.125.55` but could not connect to the origin web port it expects
-   Common with SSL/TLS mode = Full when Nginx has no listener on 443
-   Symptom seen in practice:
    -   `http://domain` works (origin `:80`)
    -   `https://domain` → 521 (origin `:443` missing)

### Quick fix (confirm diagnosis)
-   Cloudflare → SSL/TLS → set mode to Flexible
-   Flexible: visitor HTTPS → origin HTTP :80
-   Retest `https://sanrem.com.ph`

### Proper fix (keep Full / Full strict)
-   Create a Cloudflare Origin Certificate (SSL/TLS → Origin Server)
-   Install cert/key on VPS (e.g. `/etc/ssl/cloudflare/origin.pem` and `origin.key`)
-   Add Nginx `listen 443 ssl` with those files; `proxy_pass` still to `http://127.0.0.1:8919`
-   Ensure firewall allows 443
-   Cloudflare SSL mode: Full, then preferably Full (strict) with Origin Cert
-   Verify: `sudo ss -tlnp | grep 443`

### Verify Nginx + app together
-   curl -I http://127.0.0.1:8919
-   curl -I -H "Host: sanrem.com.ph" http://127.0.0.1
-   Both should return 200 before blaming Cloudflare 

---

## Part 8 — Day-2 operations

### Restart / update the site
-   cd ~/sanrem_page
-   Pull or upload new code
-   npm install (if dependencies changed)
-   npm run build
-   pm2 restart sanrem_page

### Useful checks
-   pm2 status / pm2 logs sanrem_page
-   sudo systemctl status nginx
-   sudo nginx -t
-   Browser: `http://207.148.125.55` and `https://sanrem.com.ph`

### Security notes
-   Keep app bound via Nginx proxy to localhost where possible
-   Prefer Cloudflare Full (strict) once origin cert is installed
-   Avoid `npm audit fix --force` on production without testing; upgrade next deliberately when ready

---

