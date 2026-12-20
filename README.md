# Ivorian Mango

Content about the Ivorian mango sector and the 2026 European Union suspension of fresh mango imports caused by fruit flies.

## Contents

```
landing/index.html                             French scroll-driven landing page "Mangue de Côte d'Ivoire"
landing/DEPLOY.md                              how to put the landing page online (VPS, nginx, /var/www, Certbot)
landing/deploy/                                its nginx site config
prompts/prompt-landing-mangue-ivoirienne.md    the prompt used to build the landing page
research/eu-suspension-2026.md                 research notes: causes, data, impact, response, sources
motion/                                        TikTok teaser video, cover and source (see motion/README.md)
site-video/                                    TikTok video of the live site, with logo and original music (see site-video/README.md)
```

The site is live at https://ivorianmango.maisondoudjo.com.

## Landing page

A single self-contained HTML file. Open `landing/index.html` in a browser; it needs an internet connection for fonts and for GSAP and ScrollTrigger, which load from public CDNs. Mouse-wheel scrolling is smoothed by a small built-in script.

Chapters: history, nutrition, origins, the crisis, local processing, how to help. Every figure links to the numbered source list in the footer.

The prompt describes a Next.js + Tailwind project; the landing page here is a single HTML file so it can be viewed anywhere without a build step. Its structure and GSAP code can be ported to Next.js.

## Before publishing

- Replace the illustrations with real photos where useful (orchard near Korhogo, harvest, packing station, market stall, drying unit, women's cooperative).
- Figures reflect sources consulted on 19 October 2026; recheck them if the EU decision changes.

## Credit

Built for [@BlackSun225](https://github.com/BlackSun225) · Maison DOUDJO.
