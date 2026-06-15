# Luna & Basil — Restaurant Website Template

A single, self-contained `index.html` file. No build step, no dependencies — open it in any browser, or drop it on Netlify, Vercel, GoDaddy, Squarespace, or any web host.

## How to customize for a new restaurant

**You only edit ONE place.** Scroll to the bottom of `index.html` and find:

```js
const RESTAURANT = { ... }
```

Everything on the page — name, menu, prices, hours, reviews, colors, photos — is generated from this one object. Change it, save, refresh. That's the whole workflow.

### What to edit, in order

1. **Identity** — `name`, `tagline`, `eyebrow`, `copyright`.
2. **Colors** — the `colors` block recolors the *entire* site. Change `primary`, `accent`, and `gold` to match the restaurant's brand.
3. **Photos** — the `images` block + the `img:` fields inside `featured`, `gallery`, and `menu`. Paste any image URL. **Leave a value as `""` to show an elegant warm gradient block instead** — handy before real photos arrive.
4. **Announcement bar** — `announcement` (supports HTML, e.g. `<b>`).
5. **Content blocks** — `trust`, `about`, `featured`, `special`, `menu`, `reviews`, `chef`, `events`, `faq`.
6. **Menu** — add/remove categories and items freely. Each item takes a `name`, `price`, `desc`, and `badges`. Badge options: `popular`, `vegan`, `spicy`, `gf`, `new`.
7. **Hours** — set `closed: true` on a day to mark it closed. Today's row auto-highlights.
8. **Contact** — `address`, `phone`, `email`, `parking`, and `mapsLink` (used by the Directions button + all the phone/email links).
9. **Socials** — `socials` array. The link label's first letter shows in the footer circle.

### Two things to wire up before going live (for a paying client)

- **The map** — the "Find Us" section has a styled placeholder. Replace the `<div class="map">…</div>` block with a Google Maps embed: on Google Maps → *Share* → *Embed a map* → copy the `<iframe>`.
- **The reservation form** — it currently shows a success message on submit (a working demo). To collect real bookings, point it at the client's booking provider (OpenTable/Resy/Tock) or a form service (Formspree, your email). Look for the `#resForm` submit handler near the bottom of the script — that's the one spot to connect.

### What's already done for you
Mobile-first responsive layout, sticky mobile Reserve/Order bar, scroll-in animations (with reduced-motion support), SEO metadata + Open Graph tags, LocalBusiness structured data for Google, semantic HTML, keyboard-accessible buttons and form labels, and a FAQ accordion.

> Tip for selling: duplicate `index.html` per client (`joes-pizza.html`, etc.), edit only the `RESTAURANT` object, and you've got a finished site in 20 minutes.
