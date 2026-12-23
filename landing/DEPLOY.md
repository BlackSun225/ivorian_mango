# Deploying the landing page on the VPS

This guide is for the French scroll page in `landing/` ("Mangue de Côte d'Ivoire"). The bilingual 3D page has its own
guide in [`3D/DEPLOY.md`](../3D/DEPLOY.md); the two are separate sites.

Target: **https://ivorianmango.maisondoudjo.com**, served by nginx from `/var/www/ivorianmango`,
with the site configuration in `/etc/nginx/conf.d/` and HTTPS from Certbot (Let's Encrypt).

The subdomain `ivorianmango` follows the name of the 3D site (`ivorianmango3d`) without "3d". To use another one,
replace `ivorianmango` everywhere in this guide and in `landing/deploy/ivorianmango.maisondoudjo.com.conf`
(the file name included).

The page is one self-contained `index.html`: its illustrations are inside the file, so there is no
`images/` folder and nothing to build or install on the server besides nginx and Certbot.

In the commands below, replace `<user>` with your SSH user and `<vps-ip>` with the server's address.
Run the `scp` commands from the root of this repository on your computer.

## What gets uploaded

| Local file | On the server |
|---|---|
| `landing/index.html` | `/var/www/ivorianmango/index.html` |
| `landing/deploy/ivorianmango.maisondoudjo.com.conf` | `/etc/nginx/conf.d/ivorianmango.maisondoudjo.com.conf` |

`DEPLOY.md` stays on your computer. The nginx config also refuses to serve any `.md` file or hidden
file, in case one is uploaded by mistake.

## 1. Point the domain to the VPS

In the DNS zone of `maisondoudjo.com`, add:

| Type | Name | Value |
|---|---|---|
| A | `ivorianmango` | the VPS IPv4 address |
| AAAA | `ivorianmango` | the VPS IPv6 address (only if the server has one) |

Wait until it resolves before running Certbot (step 5). Check from your computer:

```bash
ping -c 1 ivorianmango.maisondoudjo.com
```

## 2. Prepare the server

If nginx and Certbot are not installed yet (they are once one of the 3D sites is online), install them
and open the web ports (Debian or Ubuntu, firewall `ufw`):

```bash
ssh -t <user>@<vps-ip> 'sudo apt update && sudo apt install -y nginx certbot python3-certbot-nginx'
```

```bash
ssh -t <user>@<vps-ip> 'sudo ufw allow "Nginx Full"'
```

Create the web folder and make your SSH user its owner, so `scp` can write to it without `sudo`:

```bash
ssh -t <user>@<vps-ip> 'sudo mkdir -p /var/www/ivorianmango && sudo chown -R $USER:www-data /var/www/ivorianmango'
```

## 3. Upload the page

```bash
scp landing/index.html <user>@<vps-ip>:/var/www/ivorianmango/
```

Make sure nginx can read it (folder 755, file 644):

```bash
ssh <user>@<vps-ip> 'chmod -R u=rwX,go=rX /var/www/ivorianmango'
```

## 4. Install the nginx configuration

Upload the config to a temporary place, move it into `conf.d`, test it and reload nginx:

```bash
scp landing/deploy/ivorianmango.maisondoudjo.com.conf <user>@<vps-ip>:/tmp/
```

```bash
ssh -t <user>@<vps-ip> 'sudo mv /tmp/ivorianmango.maisondoudjo.com.conf /etc/nginx/conf.d/ && sudo nginx -t && sudo systemctl reload nginx'
```

`sudo nginx -t` must print `syntax is ok` and `test is successful` before the reload. The page now
answers on **http://ivorianmango.maisondoudjo.com**.

What the config does:

- serves `/var/www/ivorianmango` for `ivorianmango.maisondoudjo.com` only;
- compresses the page (about 132 KB → 47 KB);
- tells browsers to re-check `index.html` on every visit, so updates show at once;
- adds basic security headers;
- refuses hidden files and `.md` files;
- writes its own logs: `/var/log/nginx/ivorianmango.access.log` and `.error.log`.

## 5. Turn on HTTPS with Certbot

```bash
ssh -t <user>@<vps-ip> 'sudo certbot --nginx -d ivorianmango.maisondoudjo.com --redirect'
```

Certbot gets the certificate, adds an HTTPS (`443`) server block to the same file in `conf.d`, and
redirects all HTTP traffic to HTTPS. Certificates renew automatically. Check that renewal works with:

```bash
ssh -t <user>@<vps-ip> 'sudo certbot renew --dry-run'
```

HTTPS also matters for the page itself: the "Copier" button of the contact card uses the browser
clipboard, which only works on secure (HTTPS) pages.

## 6. Check the site

```bash
curl -I https://ivorianmango.maisondoudjo.com
```

Expect `HTTP/2 200` or `HTTP/1.1 200` with `content-type: text/html; charset=utf-8`. Then open the
address in a browser, on a phone too, and scroll through the page. Visitors need an internet
connection for the fonts (Google Fonts) and the animation libraries (GSAP and ScrollTrigger from
public CDNs).

The link preview (when the address is shared) uses the share image of the 3D site,
`https://ivorianmango3d.maisondoudjo.com/images/share.jpg`, so it shows only once the 3D site is online
too (see `3D/DEPLOY.md`).

## Updating the site later

Upload the page again. nginx does not need a reload for content changes.

```bash
scp landing/index.html <user>@<vps-ip>:/var/www/ivorianmango/
```

After every upload, make the new files readable by nginx. A file copied with private permissions
(often `600`) is refused with **403 Forbidden**: the page loads with missing parts.

```bash
ssh <user>@<vps-ip> 'chmod -R u=rwX,go=rX /var/www/ivorianmango'
```

If you change the nginx config, upload it again with step 4. Certbot's HTTPS lines are in the server's
copy of the file, so edit that copy on the server (`sudo nano /etc/nginx/conf.d/ivorianmango.maisondoudjo.com.conf`),
or re-run step 5 after replacing it.

## Troubleshooting

| Symptom | Likely cause and fix |
|---|---|
| `403 Forbidden` | nginx can't read the file: rerun the `chmod` command of step 3 (also after each update). |
| `404 Not Found` on the home page | `index.html` isn't in `/var/www/ivorianmango/`: check with `ssh <user>@<vps-ip> 'ls -l /var/www/ivorianmango'`. |
| The default nginx page shows instead of the site | the DNS points elsewhere, or `server_name` doesn't match: check the record of step 1 and `sudo nginx -T \| grep ivorianmango`. |
| Certbot fails ("Timeout during connect", "NXDOMAIN") | the DNS doesn't resolve yet, or port 80 is closed: wait for DNS, then open the firewall (step 2). |
| `scp: Permission denied` | the web folder isn't owned by your user: rerun the `chown` command of step 2. |
| No picture in link previews | the 3D site isn't online yet: its `images/share.jpg` is used for the preview. |
| Changes don't appear | reload the page without cache (Ctrl+Shift+R / Cmd+Shift+R). |

For anything else, read the error log:

```bash
ssh -t <user>@<vps-ip> 'sudo tail -n 50 /var/log/nginx/ivorianmango.error.log'
```
