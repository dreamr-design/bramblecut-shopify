<p align="center"><!-- theme:hero --><img src=".github/assets/hero.gif" width="100%" alt="Scrolling through the Bramblecut Farm home page"><!-- /theme:hero --></p>

<!-- theme:title --><h1 align="center">Bramblecut</h1><!-- /theme:title -->

<p align="center"><!-- theme:tagline -->A small organic farm: CSA farm-share boxes, farm stand, farm dinners<!-- /theme:tagline --></p>

<!-- theme:badges -->
<p align="center">
  <a href="https://dreamr-design.github.io/dreamr-web/websites/bramblecut/preview"><img src="https://img.shields.io/badge/demo-live-862612" alt="demo: live"></a>
  <a href="https://github.com/dreamr-design/bramblecut-shopify"><img src="https://img.shields.io/badge/format-Shopify-862612" alt="format: Shopify"></a>
  <img src="https://img.shields.io/badge/version-0.1.0-862612" alt="version: 0.1.0">
  <a href="LICENSE.md"><img src="https://img.shields.io/badge/license-free-862612" alt="license: free"></a>
  <a href="https://dreamr-design.github.io/dreamr-web"><img src="https://img.shields.io/badge/more%20themes-Dreamr-862612" alt="more themes: Dreamr"></a>
</p>
<!-- /theme:badges -->

Bramblecut Farm, a fictional five-person certified organic vegetable farm on 22 acres of Driftless hillside near Viroqua, Wisconsin. It sells a twenty-week CSA (the Stand Card, Half, Full and Kitchen shares, with pay-in-4 and sliding-scale options), runs an honor-box farm stand, and hosts four farm dinners a year at one long table in the squash field. The whole site is dressed as seed packets and produce crates, printed in two inks on kraft.

Live demo: https://dreamr-design.github.io/dreamr-web/websites/bramblecut/preview

Source repo: https://github.com/dreamr-design/bramblecut-shopify

<!-- theme:callout -->

> [!NOTE]
> This theme is free to use on any site, personal or commercial. The "Free theme by Dreamr" credit in the footer stays; to remove it, get a [credit-removal license](https://dreamr-design.github.io/dreamr-web/license).

<!-- /theme:callout -->

## Quick start

Download this repo as a zip. In your Shopify admin, open Online Store, Themes, choose Add theme, Upload zip file, and pick it. Or push the folder with Shopify's command line tool:

```
npx @shopify/cli@5 theme push --unpublished
```

Set your store's currency to USD, in Settings, General, before you import the demo products: their prices are in USD, and the import file names no currency, so Shopify reads each price in your store's own. Then, in Products, choose Import and pick `demo-products.csv` from this repo. Shopify downloads each picture from the theme's live demo. They show at `/collections/all`; delete them once your own products are in, since every store page shows whatever your store sells.

Make the pages: in Online Store, Pages, add one page per line below with that title, leave its content empty, and pick its template under Theme template. Shopify gives the page its address from the title, so set the address under Search engine listing to the one named here, which the theme's links use.

- Shares and pricing: template `pricing`, address `/pages/pricing`
- About the farm: template `about`, address `/pages/about`
- Write to the farm: template `contact`, address `/pages/contact`

Make the menu: in Content, Menus, add those pages, the Blog and All products to the Main menu. The header shows that menu, the account link and the cart count; pick another menu in the header's own settings.

Write your posts in Content, Blog posts, in the News blog every store starts with, each with an excerpt, a featured image and that image's alt text. Shopify has no import for posts, so the demo's are not in this repo; read them at the live demo above.

Then choose Customize on the theme. Every section of every page can be edited, moved, removed or added to another page. The business name, address, hours and copyright line are fields of the Header and Footer sections, and the services sit in Theme settings. To check the theme after a change to its code:

```
npx @shopify/cli@5 theme check
```

## Contents

- [Pages](#pages)
- [Settings](#settings)
- [Built-in services](#built-in-services)
- [Design DNA](#design-dna)
- [Fonts](#fonts)
- [License](#license)

## Pages

- `/` Bramblecut Farm
- `/pages/pricing` Shares and pricing
- `/pages/about` About the farm
- `/pages/contact` Write to the farm
- `/blogs/news` Farm notes

The pages show the email address support@dreamr.design: replace it with your own.

## Settings

- `chatsy_agent_id`: Chatsy agent id. Create a free AI chat agent at https://chatsy.ai, paste its id here, and a chat button appears on every page. Leave empty for no chat button.
- `slapform_form_id`: Slapform form id. Create a free form at https://slapform.com and paste its id here; every form on the site then delivers to your inbox with spam protection.

## Built-in services

### AI chat with Chatsy

Set `chatsy_agent_id` and a chat button in the theme's accent color appears on every page. Create an agent free at [chatsy.ai](https://chatsy.ai): it answers visitors from your own knowledge base.

### Working forms with Slapform

Set `slapform_form_id` and every form on the site (index, pricing, contact) delivers to your inbox. Create a form free at [slapform.com](https://slapform.com); no server needed. A form's `data-slapform-success` attribute sets its thank-you text.

## Design DNA

[DESIGN.md](DESIGN.md) describes the palette, type, spacing and signature moves so a designer or an AI assistant can extend the site in the same voice.

## Fonts

Google Fonts: Alfa Slab One, Courier Prime, Libre Franklin, Stardos Stencil.

## License

The `free` license: use it on any site and keep the footer credit. See `LICENSE.md`.

---

A free theme by [Dreamr](https://dreamr-design.github.io/dreamr-web). More themes: https://dreamr-design.github.io/dreamr-web
