---
layout: blog-post
title: "How to See What Shopify Apps a Store Is Using"
description: "Find Shopify app evidence in public storefront pages, check whether an integration is active, and understand which apps a detector can miss."
slug: how-to-see-shopify-apps
date: 2026-12-07 16:51:00 +0330
last_modified_at: 2026-12-07 16:51:00 +0330
author: welookup-research
image: /blog/assets/images/shopify-apps-guide.avif
image_alt: "WeLookup guide cover with a checklist for Shopify app evidence"
primary_query: "how to see what shopify apps a store is using"
cta_campaign: shopify_app_detection
answer: "Check a public Shopify storefront for visible app widgets, app embed markup, and requests to identifiable vendors. Compare the homepage and a product page. An app detector can organize these clues, but only a store administrator can verify the full installed-app list."
cta_label: "Check public Shopify app signals in Chrome"
cta_copy: "Use the WeLookup side panel to check public storefront evidence. The free, lightweight extension runs the analysis locally in Chrome."
---

## Pick a feature before looking for an app

If you want to identify a review, subscription, or search app, open the page where a shopper actually uses that feature. A product page is a better starting point for reviews or subscriptions. A homepage may be enough for an email signup form. Record the URL and consent state so another person can repeat the check.

## Check public evidence in Chrome

1. Open the relevant page and identify the widget you want to explain.
2. Inspect the rendered widget in **Elements**. Look for an identifiable vendor name, a related iframe, or markup tied to the widget.
3. Open **DevTools → Network**, reload, and look for requests that initialize the feature. Check the initiator and make sure the request belongs to the widget you are investigating.
4. Compare a second public page. Record the vendor, the matched evidence, and your confidence.

Shopify's [theme app extension documentation](https://shopify.dev/docs/apps/build/online-store/theme-app-extensions) describes app blocks and app embeds. Both can contribute public evidence, depending on the theme and where the merchant enabled the feature. A vendor domain in a script can be a clue. A vendor request linked to a visible widget is stronger.

## Interpret detection results

In the illustrated WeLookup session, Shopify is grouped under Web Platform, Klaviyo appears under two categories, and Open Graph appears under Miscellaneous. Count Klaviyo once when recording vendors. Open Graph describes page metadata and should stay out of an installed-app count.

An app detector's confidence label describes the strength of a match. For an important finding, keep the original evidence beside the vendor name. A reference in an old script does not establish that the feature still runs. On the Allbirds homepage inspected on December 7, 2026, Shopify theme metadata was observable in the source. That platform clue by itself supports no conclusion about which apps the merchant installed.

See the [WeLookup Technology product walkthrough](/#product) for the side panel controls.

{% include article-cta.html label=page.cta_label copy=page.cta_copy %}

<figure class="blog-product-screenshot">
  <img src="/blog/assets/images/welookup-technology-example.avif" width="840" height="1440" alt="WeLookup Technology panel grouping Shopify, Klaviyo and Open Graph with confidence labels" loading="lazy">
  <figcaption>WeLookup Technology panel captured for the product demo. The example illustrates how to read the interface.</figcaption>
</figure>

## What public inspection misses

Apps that operate in Shopify Admin, on a server, or behind an authenticated experience may leave no recognizable storefront signal. An app can also appear on one page type and be absent on another. If the merchant is your client, compare observations with their administrator's app list.

## Frequently asked questions

### Does “no app detected” mean the store has no apps?

It means no matching signal was seen under the conditions you checked. Test the relevant page and interaction, or ask the merchant to verify.

### Can an analytics service count as a Shopify app?

An analytics request establishes that the browser contacted a service. The installation method may be a Shopify app, direct code, or a tag manager. Keep those conclusions separate.

### Where do I look in WeLookup?

Open **Technology** on the storefront and use search and category filters. WeLookup runs the analysis locally in Chrome. For more on verifying signals, read the [website technology detection guide](/blog/how-to-detect-website-technology/) and the [guide to identifying a Shopify theme](/blog/how-to-identify-shopify-theme/).
