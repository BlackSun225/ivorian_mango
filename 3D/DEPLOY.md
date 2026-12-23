# Deploying the 3D page on the VPS

Target: **https://ivorianmango3d.maisondoudjo.com**, served by nginx from `/var/www/ivorianmango3d`,
with the site configuration in `/etc/nginx/conf.d/` and HTTPS from Certbot (Let's Encrypt).

The page is static: one `index.html` and an `images/` folder. There is nothing to build or install
on the server besides nginx and Certbot.

In the commands below, replace `<user>` with your SSH user and `<vps-ip>` with the server's address.
Run the `scp` commands from the root of this repository on your computer.

## What gets uploaded

| Local file | On the server |
|---|---|
| `3D/index.html` | `/var/www/ivorianmango3d/index.html` |
| `3D/images/` (11 photos, the share image and `CREDITS.md`) | `/var/www/ivorianmango3d/images/` |
| `3D/deploy/ivorianmango3d.maisondoudjo.com.conf` | `/etc/nginx/conf.d/ivorianmango3d.maisondoudjo.com.conf` |

`README.md` and `DEPLOY.md` stay on your computer. The nginx config also
refuses to serve any `.md` file or hidden file, in case one is uploaded by mistake.

## 1. Point the domain to the VPS

In the DNS zone of `maisondoudjo.com`, add:

| Type | Name | Value |
|---|---|---|
| A | `ivorianmango3d` | the VPS IPv4 address |
| AAAA | `ivorianmango3d` | the VPS IPv6 address (only if the server has one) |

Wait until it resolves before running Certbot (step 5). Check from your computer:

```bash
ping -c 1 ivorianmango3d.maisondoudjo.com
```

## 2. Prepare the server (first time only)

Install nginx and Certbot (Debian or Ubuntu), and open the web ports if the firewall is `ufw`:

```bash
ssh -t <user>@<vps-ip> 'sudo apt update && sudo apt install -y nginx certbot python3-certbot-nginx'
```

```bash
ssh -t <user>@<vps-ip> 'sudo ufw allow "Nginx Full"'
```

Create the web folder and make your SSH user its owner, so `scp` can write to it without `sudo`:

```bash
ssh -t <user>@<vps-ip> 'sudo mkdir -p /var/www/ivorianmango3d && sudo chown -R $USER:www-data /var/www/ivorianmango3d'
```

## 3. Upload the site

```bash
scp 3D/index.html <user>@<vps-ip>:/var/www/ivorianmango3d/
```

```bash
scp -r 3D/images <user>@<vps-ip>:/var/www/ivorianmango3d/
```

Make sure nginx can read everything (folders 755, files 644):

```bash
ssh <user>@<vps-ip> 'chmod -R u=rwX,go=rX /var/www/ivorianmango3d'
```

## 4. Install the nginx configuration

Upload the config to a temporary place, move it into `conf.d`, test it and reload nginx:

```bash
scp 3D/deploy/ivorianmango3d.maisondoudjo.com.conf <user>@<vps-ip>:/tmp/
```

```bash
ssh -t <user>@<vps-ip> 'sudo mv /tmp/ivorianmango3d.maisondoudjo.com.conf /etc/nginx/conf.d/ && sudo nginx -t && sudo systemctl reload nginx'
```

`sudo nginx -t` must print `syntax is ok` and `test is successful` before the reload. The page now
answers on **http://ivorianmango3d.maisondoudjo.com**.

What the config does:

- serves `/var/www/ivorianmango3d` for `ivorianmango3d.maisondoudjo.com` only;
- compresses the page (about 209 KB → 74 KB);
- tells browsers to re-check `index.html` on every visit, so updates show at once, and to keep the
  photos for 30 days;
- adds basic security headers;
- refuses hidden files and `.md` files;
- writes its own logs: `/var/log/nginx/ivorianmango3d.access.log` and `.error.log`.

## 5. Turn on HTTPS with Certbot

```bash
ssh -t <user>@<vps-ip> 'sudo certbot --nginx -d ivorianmango3d.maisondoudjo.com --redirect'
```

The first time, Certbot asks for an email address (for expiry warnings) and for agreement to the terms.
It then gets the certificate, adds an HTTPS (`443`) server block to the same file in `conf.d`, and
redirects all HTTP traffic to HTTPS. Certificates renew automatically. Check that renewal works with:

```bash
ssh -t <user>@<vps-ip> 'sudo certbot renew --dry-run'
```

HTTPS also matters for the page itself: the "Copier" button of the contact card uses the browser
clipboard, which only works on secure (HTTPS) pages.

## 6. Check the site

```bash
curl -I https://ivorianmango3d.maisondoudjo.com
```

Expect `HTTP/2 200` or `HTTP/1.1 200` with `content-type: text/html; charset=utf-8`. Then open the
address in a browser, on a phone too, and scroll through the page. Visitors need an internet
connection for the fonts (Google Fonts) and the animation libraries (cdnjs, unpkg).

## Updating the site later

Upload only what changed. nginx does not need a reload for content changes.

```bash
scp 3D/index.html <user>@<vps-ip>:/var/www/ivorianmango3d/
```

```bash
scp -r 3D/images <user>@<vps-ip>:/var/www/ivorianmango3d/
```

After every upload, make the new files readable by nginx. A file copied with private permissions
(often `600`) is refused with **403 Forbidden**: the page loads but the card photos stay blank.

```bash
ssh <user>@<vps-ip> 'chmod -R u=rwX,go=rX /var/www/ivorianmango3d'
```

Then check that a photo is served (expect `200` and `content-type: image/jpeg`):

```bash
curl -I https://ivorianmango3d.maisondoudjo.com/images/share.jpg
```

If you replace a photo but keep its file name, browsers that already cached it may show the old one
for up to 30 days. Give the new photo a new file name (and update `index.html`) to avoid that.

If you change the nginx config, upload it again with step 4. Certbot's HTTPS lines are in the server's
copy of the file, so edit that copy on the server (`sudo nano /etc/nginx/conf.d/ivorianmango3d.maisondoudjo.com.conf`),
or re-run step 5 after replacing it.

## Troubleshooting

| Symptom | Likely cause and fix |
|---|---|
| `403 Forbidden`, or the page loads but the card photos stay blank | nginx can't read the files: rerun the `chmod` command of step 3. For the photos, check one with `curl -I https://ivorianmango3d.maisondoudjo.com/images/share.jpg`: `403` means they were uploaded with private permissions. |
| `404 Not Found` on the home page | `index.html` isn't in `/var/www/ivorianmango3d/`: check with `ssh <user>@<vps-ip> 'ls -l /var/www/ivorianmango3d'`. |
| Photos missing on the product cards | the `images/` folder wasn't uploaded, or was uploaded inside another folder (it must be `/var/www/ivorianmango3d/images/achard.jpg`, not `…/images/images/…`). |
| The default nginx page shows instead of the site | the DNS points elsewhere, or `server_name` doesn't match: check the record of step 1 and `sudo nginx -T \| grep ivorianmango3d`. |
| Certbot fails ("Timeout during connect", "NXDOMAIN") | the DNS doesn't resolve yet, or port 80 is closed: wait for DNS, then open the firewall (step 2). |
| `scp: Permission denied` | the web folder isn't owned by your user: rerun the `chown` command of step 2. |
| Changes don't appear | reload the page without cache (Ctrl+Shift+R / Cmd+Shift+R). |

For anything else, read the error log:

```bash
ssh -t <user>@<vps-ip> 'sudo tail -n 50 /var/log/nginx/ivorianmango3d.error.log'
```
