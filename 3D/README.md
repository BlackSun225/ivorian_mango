# Mangue Ivoire · 3D scroll landing page

A bilingual (French by default, English on the FR / EN switch) scroll-driven landing page about the Kent mango in Côte d'Ivoire, focused on the fruit and what is made from it.

Open `index.html` in a browser. It needs an internet connection for the Google Fonts (Playfair Display, Outfit) and for GSAP, ScrollTrigger (cdnjs) and Lenis (unpkg).

To put it online at https://ivorianmango3d.maisondoudjo.com (VPS, nginx, Certbot), follow [DEPLOY.md](DEPLOY.md). The nginx site config is in `deploy/`.

## Chapters

1. **La mangue Kent (hero):** three Kent mangoes hang on long stalks under a leafy branch with clusters of long leaves, some still bronze. The main one turns in pseudo-3D and follows the mouse; as you scroll, the branch bends under its weight, the stalk snaps at the fruit and the mango falls into the next chapter. The other two mangoes and the broken stalk stay on the tree, and the branch springs back.
2. **Origines:** the falling mango lands on a pinned route that runs between five date cards: India (cultivated for 4,000 to 6,000 years), East Africa (Arab and Persian traders, 9th–10th centuries), the Portuguese (16th century), Florida and the Kent variety (1944), and Côte d'Ivoire (71 t exported in 1981, over 40,000 t in 2019).
3. **Pourquoi ici:** a savanna orchard grows as you scroll: the harmattan haze, then panicles of flowers, then fruit; rainfall, dry season and harvest figures.
4. **Où elle pousse:** a map of Côte d'Ivoire with the northern mango zone, the producing towns (Korhogo, Sinématiali, Ferkessédougou, Boundiali, Odienné, Katiola), the packing stations and the port of Abidjan.
5. **Anatomie (pinned, 6 steps):** the mango turns; two cuts either side of the flat stone free the two cheeks and the middle slice; one cheek is scored and turned inside out (hedgehog cut); a cross-section shows skin, flesh, stone, seed coat and kernel; the cleaned, fibrous stone turns; the stone opens like a shell and frees the kidney-shaped kernel.
6. **Composition:** the flesh per 100 g (water, sugars, fibre), vitamins and minerals as a share of the daily value, and the weight of each part of the fruit.
7. **L'économie:** production, exports to the EU, rank in West Africa, people who live from the mango, and the flowering and harvest calendar.
8. **Du verger à l'assiette (pinned):** eight steps one at a time (flowering, harvest, de-sapping, washing and sorting, inspection, grading and packing, cold-chain export, local processing), each with a self-drawing illustration on a disc, a progress ring and step buttons; then a band on the 4 kg export carton and ripening.
9. **Dérivés:** a horizontal carousel of 11 products from the ripe flesh, the green mango, the stone and the skin; hovering or tapping a card reveals a photo (credits in `images/CREDITS.md` and the page footer).

The footer ends with the Maison DOUDJO badge: clicking it opens a contact card with the email address, a copy button, an email button and the GitHub link.

## How the 3D works

- **Mango:** a body with an oval cross-section around a slightly bent axis, built from a radius profile `R(y)`, so its outline changes as it turns (wide face, then narrow side). The red, orange and green blush and the pale lenticels are placed on the surface and slide across as it turns, while the light stays fixed.
- **Cheeks:** each cheek is computed from the opening angle, from edge-on to facing the viewer, with the orange cut face and its fibres.
- **Stone and kernel:** a flat body with thickness, used for the middle slice and the fibrous stone; the stone opens on its long edge like a shell.
- **The fall:** a fixed overlay takes over from the hero mango when the stalk snaps and interpolates position, scale, tilt and spin to the start of the Origins route, then follows the route. Everything is a function of scroll position, so scrolling back reverses it.

## Notes

- Figures are from sources consulted in 2026; the source list is in the page footer. Where sources disagree, the page shows a range.
- The chosen language is remembered in `localStorage`.
- `prefers-reduced-motion` turns off the idle motion; scroll-driven scenes still follow the scroll.
