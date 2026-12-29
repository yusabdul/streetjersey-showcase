# streetjersey-showcase

![Two phone screens show the Street Jersey mobile homepage before and after its move from Elementor to GenerateBlocks. The homepage went from 3,547 to 1,136 KiB.](images/cover.png)

How I rebuilt [streetjersey.id](https://streetjersey.id), the site and online shop of a custom jersey maker in North Jakarta, from Elementor and a custom theme to GeneratePress and GenerateBlocks, both free.

The site content is in Indonesian. This write-up is in English, and the source code is private.

## Summary

- **Client:** Street Jersey, a maker of full-print custom jerseys and sublimation prints in Sunter, North Jakarta, since 2015.
- **Role:** WordPress Developer and SEO Specialist.
- **Job:** Replace Elementor and the custom theme. Keep WordPress, WooCommerce, SEOPress Pro and the URLs.
- **Result:** 107 existing pages, posts and products updated, and 147 new items created. Post-launch checks covered 239 pages, 524 images and 218 links, and none were broken.
- **Released:** 23 December 2026. The previous version dates from 25 January 2024.
- **Duration:** 29 days: 27 days of preparation and 2 days from staging to live.

## Before and after

| Before | After |
| --- | --- |
| ![Old homepage on desktop](images/homepage-desktop-before.png) | ![New homepage on desktop](images/homepage-desktop-after.png) |
| ![Old homepage on a phone](images/homepage-mobile-before.png) | ![New homepage on a phone](images/homepage-mobile-after.png) |

## Why free GenerateBlocks

- The custom theme and Elementor had become bloated.
- I wanted essential features and light pages, without heavy animation.
- The shop stayed on the same WordPress install, so I did not have to rebuild the products or the Google connection during the move.
- Page content is stored as WordPress blocks, so it can be edited in the built-in editor.
- There is no page builder license to pay for.
- I maintain it the same way as my other GeneratePress and GenerateBlocks sites.

## Process

1. Audited the old site and wrote a new sitemap.
2. Built the wireframe and design system, and reviewed them on Vercel.
3. Added the real content and mapped every old URL.
4. Converted the wireframe to GenerateBlocks, with a child theme and an installer plugin.
5. Audited the build, fixed the findings and tested on staging.
6. Launched, then checked pages, links and redirects.
7. Added WhatsApp ordering, a quote form and new service pages in the first week.

## Tools

| Purpose | Tool |
| --- | --- |
| Theme and blocks | GeneratePress (free), GenerateBlocks (free) |
| Catalogue and cart | WooCommerce |
| Orders and quotes | WhatsApp, Fluent Forms, Cloudflare Turnstile |
| SEO and redirects | SEOPress Pro |
| Wireframe hosting | Vercel, GitHub |
| Hosting and cache | Hostinger, LiteSpeed Cache, Cloudflare |
| AI assistance | Claude |

## Plugins before and after

| Before | After |
| --- | --- |
| Elementor and the eiShop add-on | Removed, replaced by GenerateBlocks |
| eiShop theme | GeneratePress and a child theme |
| Contact Form 7 | Fluent Forms |
| Midtrans and IndoOngkir at checkout | Orders sent to WhatsApp |
| Classic Editor | Turned off |
| WooCommerce, SEOPress Pro, LiteSpeed Cache, Site Kit, Google Analytics for WooCommerce, Cloudflare Turnstile | Kept |

## Challenges and fixes

| Challenge | Fix |
| --- | --- |
| 144 old URLs had to keep working | Kept 134 unchanged, redirected 8 with a 301 and removed 2 |
| 25 products had to keep their history | Kept the same product IDs and URLs |
| The minimum order is 12, but prices are per piece | The cart enforces 12 for the 22 custom products |
| Orders need a mockup, a name list and a down payment | The cart sends the order to WhatsApp instead of a checkout page |
| 20 products had no size option | Added a quantity field per size, carried into the cart and the WhatsApp message |
| The cart page relied on the old theme's code | The child theme points it to the WooCommerce cart |
| Classic Editor stripped SVG icons on save | Turned Classic Editor off |
| Form emails did not arrive | Sent them through SMTP |

## Results

| Homepage, PageSpeed | Mobile before | Mobile after | Desktop before | Desktop after |
| --- | --- | --- | --- | --- |
| Performance | 90 | 97 | 98 | 99 |
| First Contentful Paint | 2.3 s | 1.4 s | 0.6 s | 0.3 s |
| Largest Contentful Paint | 3.1 s | 2.5 s | 0.7 s | 0.5 s |
| Total Blocking Time | 80 ms | 105 ms | 70 ms | 12 ms |
| Unused JavaScript | 319 KiB | 278 KiB | 298 KiB | 278 KiB |

- **Page weight:** the mobile homepage went from 3,547 KiB to 1,136 KiB.
- **How I measured:** "before" is one test on 22 December 2026. "After" is the median of five tests per device on 29 December 2026. All used Lighthouse 13.9.0.
- **Variation:** the five new tests ranged from 87 to 97 on mobile and from 85 to 100 on desktop.
- **GTmetrix after launch:** grade A, Performance 99%, Structure 97%, tested from Seattle in desktop Chrome on 29 December 2026.

## Links

- Live site: https://streetjersey.id
- Author: [yusabdul](https://github.com/yusabdul)
