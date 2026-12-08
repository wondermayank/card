<div align="center">

# 💌 Card Studio

### 300+ interactive invitations & 35+ occasion card makers — with 15+ more coming soon

Pick a style · type your names · customize · save or download as **one HTML file**

[![Live](https://img.shields.io/badge/🌐_Live-card.wondermayank.in-573AFC?style=for-the-badge)](https://card.wondermayank.in)
[![GitHub](https://img.shields.io/badge/GitHub-wondermayank%2Fcard-181717?style=for-the-badge&logo=github)](https://github.com/wondermayank/card)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE-MIT)
[![License: Apache 2.0](https://img.shields.io/badge/License-Apache_2.0-blue?style=for-the-badge)](LICENSE-APACHE)
[![Made with Three.js](https://img.shields.io/badge/Three.js-r128-black?style=for-the-badge&logo=threedotjs)](https://threejs.org)
[![GSAP](https://img.shields.io/badge/GSAP-3.12-88CE02?style=for-the-badge&logo=greensock&logoColor=white)](https://gsap.com)

[🌐 Card Studio Hub](https://card.wondermayank.in) &nbsp;•&nbsp; [💌 Interactive 3D Studio (`card.html`)](https://card.wondermayank.in/card.html) &nbsp;•&nbsp; [💍 Wedding · 130](https://card.wondermayank.in/card.html) &nbsp;•&nbsp; [🥂 Anniversary · 70](https://card.wondermayank.in/card.html) &nbsp;•&nbsp; [🎂 Birthday · 100](https://card.wondermayank.in/card.html)

</div>

---

## 🌟 What's Inside

1. **[`index.html`](https://card.wondermayank.in)** — **Card Studio Gallery**: searchable hub with **35+ dedicated occasion card makers** (Birthday, Anniversary, Wedding, Wedding v2, Valentine, Thank You, Graduation, Housewarming, Bon Voyage, New Baby, Christmas, New Year, Halloween, Easter, Sympathy, Apology, Self-Care & more) — plus **15+ more coming soon**.
2. **[`card.html`](https://card.wondermayank.in/card.html)** — **Interactive 3D Cards Studio**: **300 interactive Wedding (130), Anniversary (70) & Birthday (100) invitations** bundled in one standalone HTML file with 3D falling effects, wax seals, live countdowns, photo upload, Hindi/English toggle, and single-file HTML export.

## ✨ Features

| | |
|---|---|
| 💌 **6 opening animations** | Envelope flap, gate, curtain, zoom-in, shutters and iris, all opened by tapping a wax-style seal |
| 🌸 **3D falling effects** | Petals, hearts, sparkles, stars, confetti and balloons drawn with Three.js & React Three Fiber |
| ✍️ **Handwritten fonts** | 12 script fonts: Great Vibes, Allura, Parisienne, Pinyon Script, Alex Brush and more |
| 🎨 **31 colour palettes** | Ivory Lace, Lilac Dream, Lake Como, Velvet Wine, Confetti Pop, Neon Night and more |
| ⏳ **Live countdown** | Days, hours, minutes and seconds to your date |
| 📝 **Edit in place** | Names, date, venue and message, all inside the card |
| 💾 **Save** | Saved cards stay on the device (`localStorage`) |
| 📥 **Download as HTML** | One self-contained file you can host anywhere or send to friends |
| 🔗 **Share link** | Copies a link that rebuilds your exact card |
| 💌 **RSVP** | Guests send a response, stored on their device |
| 🎵 **Sound** | Chime on open plus a soft looping music pad (Web Audio + Howler.js, generated in code, no audio files) |
| 🪞 **Neumorphic gallery** | Soft light UI (`index.html`) with live search across all 35+ occasion cards & `card.html` |
| 🌺 **Code-drawn art** | Procedural florals, bunting, a lake-and-mountain scene and a birthday cake, different for every template |
| 🖼️ **Photo upload** | Add your own photo, it is resized and shown in the hero frame |
| 🇮🇳 **English and हिन्दी** | Switch the card language, with a handwritten Devanagari font |
| 🔎 **Easy browsing** | Search, Surprise me, ‹ › template arrows, big Close button, Esc and arrow-key shortcuts, phone Back button |
| 📱 **Phone first** | Phone frame on desktop, full screen on mobile, reduced-motion friendly |

## 🎉 Occasions Included (+ 15+ More Coming Soon)

- **Interactive Studio**: [`card.html`](https://card.wondermayank.in/card.html) (300 Wedding, Anniversary & Birthday templates)
- **Celebrations & Milestones**: Birthday, Anniversary, Wedding, Wedding v2, Graduation, New Baby, Housewarming, New Home, Retirement, Balloon Celebration, Celebrating Moments
- **Love & Gratitude**: Valentine, Thank You, Crush Ask Out, Long Distance, Missing You, Thinking of You, Friendship (Bestie), Just Because, Apology
- **Seasonal & Special**: Christmas, New Year, Easter, Halloween, Formal Invite, Bon Voyage, Journey Ahead, Get Well Soon, Good Luck, Sympathy, Time Capsule, Wish Jar, Cat Lovers, Self-Care Reminder
- **Coming Soon**: **15+ more** occasion card makers and interactive themes on the way!

## 🧩 How 300 templates fit in `card.html`

Templates are generated from a small design kit instead of 300 copied pages:

```
template = palette × opening animation × script font × panel shape × falling effect
```

Every combination is unique inside its category. Add a palette to `PAL`, a font to `F`, or an opener to `A` and the gallery grows automatically.

## 🚀 Run it

```bash
# clone the repository
git clone https://github.com/wondermayank/card.git
cd card

# open the gallery or the 300-template studio
open index.html
open card.html

# or serve locally
npx serve .
```

Deploy to **GitHub Pages**, **Cloudflare Pages**, **Vercel** or **Netlify** with no build step — live at **[card.wondermayank.in](https://card.wondermayank.in)**.

## 🛠️ Built with

[React Three Fiber](https://r3f.docs.pmnd.rs) · [GSAP](https://gsap.com) · [Three.js](https://threejs.org) · [PixiJS](https://pixijs.com) · [Lottie](https://airbnb.io/lottie) · [Anime.js](https://animejs.com) · [Howler.js](https://howlerjs.com) · [Lenis](https://lenis.darkroom.engineering) · Web Audio API · Google Fonts

## ⌨️ Controls (`card.html`)

| Action | How |
|---|---|
| Open the card | Tap the seal |
| Close | ✕ button, `Esc`, tap outside, or phone Back |
| Next / previous style | ‹ › buttons or ← → keys (your names and photo stay) |
| Edit, Save, Share, Download, Music | Bottom bar |

> The bundled React Three Fiber + Three.js code makes `card.html` about 1 MB, so downloaded cards are larger than a plain page.

## 📄 License

Dual licensed under your choice of:

- [MIT](LICENSE-MIT)
- [Apache License 2.0](LICENSE-APACHE)

<div align="center">

Made with 💜 by **[Mayank (wondermayank)](https://wondermayank.in)** · Live at **[card.wondermayank.in](https://card.wondermayank.in)** · Repo **[wondermayank/card](https://github.com/wondermayank/card)**

⭐ Star the repo if it made someone smile

</div>
