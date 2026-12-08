# Friern: a mystical emporium

An e-commerce front end where the shop feels like stepping into a painting. The page opens on a framed sky;
one click and the light burns the clouds to white, and a sleeping elf appears among the flowers while leaves
and petals fall over the frame and drift down into the shop.

![One click wakes the forest: the sky burns to white and the elf appears](docs/reveal.gif)

> **Work in progress.** This is the front-end prototype; the shop is still being built (see *What comes next*).

## In memory of the illustrator

The paintings at the heart of this site are by [**@mikavvvi**](https://x.com/mikavvvi), who illustrated the music
video for TOFIE's *Let the Wind Love You Still*. She has since passed away.

Her sleeping elf among the flowers is what made me want to build this shop in the first place, and I will keep
working on it as a small way of remembering her work and sharing it with more people. If this page made you
pause for a moment, please go and look at her art.

Built for my e-commerce course at ITBS (IT Business School, Tunis), where the brief was an online shop with
AI fraud detection. This repository is the **front-end prototype**: every page of the shop, designed and working
in the browser. The back end comes next.

## Try it

![The landing: relics, the dandelion that lets its seeds go, the old wards](docs/landing.gif)

Open `index.html` through any local web server, for example:

```bash
python -m http.server 8000
```

then visit http://localhost:8000. (Opening the file directly also works in most browsers.)

## What is in it

| Page | What it does |
|---|---|
| The landing | The framed portrait and its reveal, the relics, a dandelion that releases its seeds when you hover it, butterflies, ivy that trembles and drops leaves under the cursor |
| The Emporium | Catalogue with filters by kind, search and price sorting |
| Relic pages | Illustration, story, details, quantity, related relics |
| The satchel | Cart with quantities and the free-carriage threshold |
| Checkout | Validated form, carriage options; payment is shown as Stripe's hosted page (test mode) |
| The wards | After each order, a risk score and the reasons behind it |
| Your corner | Sign in, account and order history |
| The warden's desk | Admin: overview, orders per day, the wards' queue (let an order pass or turn it away), all orders, stock |

![The emporium: filters, search, relics and the satchel](docs/shop.gif)

### The wards (fraud detection)

In this prototype the wards are a small, explainable set of rules, so you can see what they look at:
order size, disposable email domains, many copies of one item, a postal code that is not Tunisian,
numbers in a name, several orders in a few minutes. An order scoring 0.50 or more is held for a person
to review. In the full version these rules are replaced by a trained model, and the reasons it shows come
from the features that weighed most in its decision.

### How it is built

One HTML page with plain CSS and JavaScript, no framework:

- **The hero** is a stack of separate layers (sky, painting, motes of light, falling leaves and petals,
  the bronze frame, an ivy garland) composed in code. The painting's original plaque and lyrics were
  removed from the frames so the pieces can move independently.
- **The ivy** was cut out of the music video frame by frame, then arranged along a winding stem so that no
  piece repeats in a visible rhythm.
- **Pages** are views switched by the URL hash (`#shop`, `#satchel`, `#wardens-desk`…), sharing one set of
  components: buttons, fields, cards, chips, the frame style.
- **Motion** respects the system's *reduce motion* setting, and every hover effect has a cooldown.
- **Data** is sample data kept in the browser (localStorage). Nothing is sent anywhere and no payment is taken.

### What comes next

The real shop on Next.js: MongoDB for relics and orders, NextAuth for accounts, Stripe Checkout in test mode,
and the trained fraud model behind the wards.

## Credits and licence

- **Illustrations:** [@mikavvvi](https://x.com/mikavvvi), from the music video for
  [TOFIE, “Let the Wind Love You Still”](https://www.youtube.com/watch?v=evv2ghqBb_E).
- **Music:** TOFIE, “Let the Wind Love You Still”.
- The illustrations and the song are used **with permission, for this non-commercial academic project only**.
  They are not covered by this repository's licence and may not be reused.
- **Code:** written by Garaali Mohamed Amine, MIT licence (see `LICENSE`), excluding the files in `assets/`.

This is not a real shop: nothing is for sale.
