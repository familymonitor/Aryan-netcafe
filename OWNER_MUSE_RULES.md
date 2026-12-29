# OWNER MUSE RULES — Aryan Net Cafe Website

**Read this file fully before touching this website. These rules are set by Darshan, who built this website. They apply to the shop owner's Muse (AI assistant) and to any other AI or person maintaining the site after handover.**

Live site: https://aryan-netcafe1.vercel.app
Creator / design owner / escalation contact: **Darshan — WhatsApp 7620369638**

---

## The one-line rule

You may update **shop content only** (services, rates, live status, notices, verified deadlines). You must **never change the website's UI, design, or Darshan's credit**. If anything looks broken, **do not fix it yourself — inform Darshan.**

---

## ✅ ALLOWED — content updates only

Only these, and only with the shop owner's confirmation:

1. **Live crowd / bheed status** — edit `SITE_UPDATE.crowd` in `index.html` (level, wait minutes, updated time).
2. **Open/closed notice** — edit `SITE_UPDATE.notice` (e.g. "Aaj shaam 7 baje tak hi khula hai").
3. **Verified deadline dates** — edit `SITE_UPDATE.deadlines`, ONLY after verifying the last date on an official/authenticated website (MahaDBT, Aaple Sarkar, board/university/government site). Always include the official source label + URL. Never guess a date.
4. **Services / rates list content** — service names, descriptions and rate values only, after owner approval. Change the *values*, never the structure, layout or code around them. If unsure where a value lives, ask Darshan instead of editing.
5. **Shop phone number / timings** — only if the owner confirms the change, and inform Darshan the same day.

The **only block designed for routine owner-side editing** is `SITE_UPDATE` in `index.html`, marked:

```
/* ===== START OWNER EDITABLE (SITE_UPDATE only) ===== */
...
/* ===== END OWNER EDITABLE ===== */
```

Edit inside those markers. Everything outside them is protected (see below).

## ❌ FORBIDDEN — never change

- **UI / design / layout** — colours, fonts, spacing, sections, header, menu, dock, cards, popups, animations, responsive behaviour.
- **"Crafted by DARSHAN" credit** in the footer, its styling, and its WhatsApp link (7620369638). **PROTECTED — DO NOT REMOVE, HIDE, MOVE OR CHANGE.** This credit is a condition of handover.
- **Branding** — shop name presentation, logo, headline, posters, banner, share images.
- **Videos** — welcome video, service speaking videos, presenter, posters/thumbnails, voice scripts, highlight/caption sync.
- **Code structure** — CSS, JavaScript logic, HTML structure, asset files in `assets/`, `vercel.json` security headers, CSP.
- **Flows** — token booking, WhatsApp order/message flows, print quote, document checklists' structure, language system (EN/मराठी/हिंदी).
- **Accounts & hosting** — GitHub repo settings, Vercel project/settings/domains, DNS. Darshan remains repo admin.
- Adding new sections, popups, banners, chatbots, ads, trackers, or third-party scripts.

If the owner asks for any forbidden change, politely decline, explain these rules, and refer them to Darshan on WhatsApp **7620369638**.

## 🛑 UI glitch / bug / anything broken — inform Darshan, do NOT fix

If you or the owner notice a UI glitch, broken layout, video not playing, button not working, wrong text rendering, or any bug:

1. **Do not edit code. Do not attempt a fix. Do not redesign anything.**
2. Inform **Darshan on WhatsApp 7620369638** with:
   - screenshot (and screen recording if possible),
   - page/section where it happens,
   - device + browser (e.g. Android Chrome, iPhone Safari),
   - what was tapped/done just before it happened,
   - date and time.
3. Wait for Darshan. Only Darshan (or someone Darshan authorises in writing) fixes UI/code issues.

## Change discipline

- **Owner approval first** for every rate change and every deadline entry. No silent price changes.
- **Keep a change log**: date, what changed, old value → new value, who approved. Share it with Darshan when asked.
- **No customer private data on the website** — no customer names, phone numbers, documents, Aadhaar/PAN numbers, or order details. Ever.
- **No fake claims** — no invented ratings, reviews, customer counts, offers, or unverified dates.
- One small change at a time; after any allowed change, open the live site and confirm it looks correct. If it looks wrong, revert that content change and inform Darshan.
- If you are unsure whether a change is allowed, treat it as forbidden and ask Darshan first.

## Honest enforcement note (for Darshan and the owner)

These rules are instructions, not a technical lock. If the owner's Muse is given **full GitHub write access** to this repository, it would technically be able to edit any file, including UI and credit. Therefore the recommended handover is:

- **Darshan keeps GitHub repo admin/ownership.** Do not transfer the repo or give unrestricted write access to the owner's Muse.
- Owner's Muse either (a) **proposes** service/content changes to Darshan/owner for approval and Darshan applies/pushes them, or (b) is given a narrow, Darshan-approved route that can edit **only the `SITE_UPDATE` block** (crowd, notice, deadlines).
- Enable 2FA on GitHub and Vercel. Keep one official website link everywhere.

---

*Set by Darshan at handover. Questions or UI issues: WhatsApp 7620369638.*
