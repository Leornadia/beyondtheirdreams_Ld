# Beyond Contact Napping Landing Page Build Guide

A section-by-section reference for replicating the `index.html` design inside the
systeme.io page editor (page 42010489). Open `index.html` in a browser side-by-side
as your visual reference while you build.

---

## Brand kit (set these once)

**Colours.** Paste the hex codes into systeme.io's colour pickers:

| Use | Hex |
|---|---|
| Page background (cream) | `#FBF7F2` |
| Soft section panel (sand) | `#F3EAE0` |
| Accent panel (blush) | `#E9DCD0` |
| Buttons & lines (taupe) | `#C9B3A1` |
| Button hover / accents (dark taupe) | `#B49A85` |
| Headings (ink) | `#4F4A45` |
| Body text (slate) | `#6E6862` |
| Labels / captions (muted) | `#9A938B` |

**Fonts.** In systeme.io, set these per text block (closest available web fonts):

- **Display headings:** Cormorant Garamond (a high-contrast elegant serif). If not
  listed, use *Playfair Display* or *EB Garamond*.
- **Script accents** (e.g. *"away from contact napping"*): Pinyon Script. Alt: *Great Vibes*.
- **Body, buttons, labels:** Jost. Alt: *Montserrat* or *Poppins*, weight Light/Regular.
- **Labels** are UPPERCASE, ~12px, with wide letter-spacing (~0.4em).

**Buttons:** taupe `#C9B3A1` fill, white uppercase text, wide letter-spacing, square-ish
corners (2px radius). Every "Buy Now" button links to your **order-form step URL**.

---

## Section-by-section

### 1. Top bar (sticky)
Logo left (use `assets/logo.png`, ~30px tall), menu right: *The Guide · About · FAQ*,
then a taupe **Buy Now** button. Background cream with a thin bottom border `#E2D6C9`.

### 2. Hero (two columns)
- **Left:** small uppercase label "Beyond Contact Napping · A Responsive Guide" →
  large serif headline **"A gentle path"** → script line **"away from contact napping"**
  → one supporting sentence → taupe **Buy Now** button.
- **Right:** `assets/hero.jpg` (mother holding baby), rounded slightly, soft shadow.
- On mobile the image stacks above the text.

### 3. Quote band (full-width blush strip)
Centered italic serif quote:
*"In order to be able to be alone, we first need to know that we are not."*
Background `#E9DCD0`.

### 4. "Does this sound like you?" (two columns)
- **Left:** `assets/emotion.jpg` (mother & baby napping).
- **Right:** label → headline "Nap trapped & *unsure where to start*" → intro line →
  a checklist of 4 pain points (use a ✓ / tick bullet in taupe).

### 5. What's inside the guide (3 × 2 cards), *sand background `#F3EAE0`*
Centered heading block, then 6 cards. Each card: italic serif number (01 to 06), a serif
title, and 2 lines of body. Card titles & copy:

1. **Attachment 101.** Why babies seek closeness; the "why" behind every change.
2. **The Foundations.** Safe sleep space, positive associations, sleepy layers, routine, temperament.
3. **The Planning Phase.** Which nap to start with, realistic expectations, preparing.
4. **Making the Change.** The full method plus two gentle transfer techniques.
5. **Temperament Deep-Dive.** Plot 9 traits; tailored strategies per child.
6. **Bonus Resources.** Contact napping "like a boss", floor-bed option, wake-windows & schedules.

### 6. About Nicole (two columns)
- **Left:** `assets/about.jpg`.
- **Right:** label "Hello & Welcome" → headline "I'm Nicole, *here to reassure you*"
  → two short paragraphs (her bio + reassurance) → her name in script as a signature.

### 7. Everything you'll receive, *blush background `#E9DCD0`*
Centered heading, then a 2-column list of 6 items, each with a ✦ marker, a bold serif
sub-title and one line:
- The full digital guide · Step-by-step transfer method · Temperament plotting tool ·
  Wake windows & schedules · Safe sleep & floor-bed setup · Go at your own pace.
End with a centered taupe **Buy Now** button.

### 8. FAQ
Centered heading, then 4 expand/collapse rows (systeme.io "Toggle/Accordion" element):
- *Is this sleep training?* No; responsive, attachment-led, no cry-it-out.
- *What age is this for?* Babies & toddlers; schedules newborn to 3 years.
- *Do I have to stop contact napping completely?* No; your choice, any pace.
- *How do I receive it?* Instant digital download, any device.

### 9. Final CTA (full-width photo background)
Background = `assets/closing.jpg` with a dark `#4F4A45` overlay at ~42% so white text
is readable. White serif headline "You've got this" → script line
"one gentle step at a time" → one sentence → a white **Buy Now** button.

### 10. Footer
Logo, then email / website / Instagram links, then
"© Beyond Their Dreams 2026. All Rights Reserved."

---

## Images to upload to systeme.io
From the `assets/` folder: `logo.png`, `hero.jpg`, `emotion.jpg`, `about.jpg`,
`closing.jpg`. (`nursery.jpg` is an extra option if you want a photo in the
"What's inside" section.)

## Final checklist
- [ ] Every **Buy Now** button points to your order-form step URL.
- [ ] Fonts set to serif (headings) / script (accents) / sans (body) throughout.
- [ ] Colours match the brand-kit table above.
- [ ] Mobile preview checked; columns stack, text stays readable.
- [ ] Save as a reusable **template** for future course landing pages (per the meeting decision).
