---
layout: blog-post
title: "How to Identify the Shopify Theme Used by a Store"
description: "Check public theme metadata on a Shopify storefront and tell an exact theme match from a renamed, customized, or unknown theme family."
slug: how-to-identify-shopify-theme
date: 2026-12-07 16:51:00 +0330
last_modified_at: 2026-12-07 16:51:00 +0330
author: welookup-research
image: /blog/assets/images/shopify-theme-guide.avif
image_alt: "WeLookup guide cover with a checklist for Shopify theme identification"
primary_query: "how to identify the shopify theme used by a store"
cta_campaign: shopify_theme_detection
answer: "Confirm the storefront uses Shopify, then look in the public page source for theme metadata such as a name, version, or Theme Store ID. A recognizable name can be a starting point. A reliable identifier or multiple matching clues are more useful when a merchant has renamed or customized the theme."
cta_label: "Check Shopify theme evidence in Chrome"
cta_copy: "Use the WeLookup side panel to check public storefront evidence. The free, lightweight extension runs the analysis locally in Chrome."
---

## Find the published theme evidence

Open a public product page or the homepage and use **View page source**. Search for `Shopify.theme` and record the values shown, if any. You may see a merchant-facing name, schema information, a version, or a Theme Store identifier. The [Shopify Liquid theme reference](https://shopify.dev/docs/api/liquid/objects/theme) documents Shopify's theme object and cautions that its properties can change. Use storefront metadata as evidence observed on a specific URL and date.

If the source has no usable theme metadata, try another page on the same storefront. A separate frontend may expose little about a Shopify theme even when Shopify powers part of the commerce experience.

## Distinguish a name, a family, and an exact match

| Observation | Report it as |
| --- | --- |
| Merchant-facing label in public metadata | Published theme label |
| Known Theme Store ID with consistent supporting signals | Strong evidence of the corresponding base theme |
| Several characteristic assets or patterns, but no reliable identifier | Likely theme family |
| Visual similarity by itself | Insufficient evidence |

A recognizable base theme may still include extensive custom code. When you need to reproduce a feature, identify the feature separately. A reviews widget, for instance, may come from a [Shopify app](/blog/how-to-see-shopify-apps/) rather than the theme.

## Worked example: a custom storefront label

On December 7, 2026, the [Allbirds homepage](https://www.allbirds.com/) exposed a theme object whose published label was `[DNAM Theme July 2026]`. It showed `allbirds-theme` as the schema name, version `1.231.12`, and a null Theme Store ID. You can report the label and version as observed metadata. The captured information is insufficient to identify an original Theme Store listing.

The WeLookup screenshot below shows a separate demo with an exact Dawn match. Read the confidence wording before describing a result in a handoff or client report.

See the [WeLookup Overview product walkthrough](/#product) for the side panel controls.

{% include article-cta.html label=page.cta_label copy=page.cta_copy %}

<figure class="blog-product-screenshot">
  <img src="/blog/assets/images/welookup-overview-example.avif" width="840" height="1440" alt="WeLookup Overview showing Shopify confirmed and Dawn marked as an exact theme in a demo storefront" loading="lazy">
  <figcaption>WeLookup Overview panel captured for the product demo. The example illustrates how to read the interface.</figcaption>
</figure>

## Frequently asked questions

### Can I identify a customized Shopify theme?

Sometimes you can identify its base or family from remaining evidence. The result describes the evidence available on the public storefront. It does not specify the custom code, settings, or merchant's unpublished themes.

### Why is the Theme row missing in WeLookup?

WeLookup shows theme evidence in **Overview** for confirmed Shopify storefronts. Start with the platform summary. If Shopify remains unconfirmed, use the [manual technology checks](/blog/how-to-detect-website-technology/) and record what is uncertain.

### Can I recreate a store just by choosing its theme?

A theme may provide the layout foundation. The finished experience can also depend on theme settings, content, apps, and custom work. Use your research to make a list of requirements before choosing a theme.
