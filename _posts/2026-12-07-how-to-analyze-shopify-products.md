---
layout: blog-post
title: "How to Analyze a Shopify Store’s Public Product Catalog"
description: "Build a reproducible sample of public Shopify products, collections, variants and displayed prices, then export it for comparison."
slug: how-to-analyze-shopify-products
date: 2026-12-07 16:51:00 +0330
last_modified_at: 2026-12-07 16:51:00 +0330
author: welookup-research
image: /blog/assets/images/shopify-catalog-guide.avif
image_alt: "WeLookup guide cover with a checklist for public Shopify catalog research"
primary_query: "how to analyze a shopify store’s public product catalog"
cta_campaign: shopify_product_catalog
answer: "Start with a public Shopify collection, record the products and prices you can see, and note the currency, market, date, and variant settings. Use the same sampling rules across stores. Export the public observations to a spreadsheet for comparison."
cta_label: "Explore public Shopify catalogs in Chrome"
cta_copy: "Use the WeLookup side panel to check public storefront evidence. The free, lightweight extension runs the analysis locally in Chrome."
---

## Set up a comparison you can repeat

Choose a question before collecting rows. For a pricing benchmark, select comparable products from the same collection type. For assortment research, decide whether you are comparing unique products, variants, or the way items are grouped into collections.

Record the storefront, collection URL, capture date, market and displayed currency. Set a stopping rule, such as the first 20 unique products in the default sort order. Report that rule alongside any count or price range. A store with the same product in three collections still has one unique product in a deduplicated sample.

## Record prices and variants consistently

Use the product URL or handle as the product-level key. For a variant-level comparison, keep one row per selected size or color and record the corresponding price. Keep sale and regular prices in separate columns. For a product showing “From,” record the displayed minimum or verify the variant you want to compare. Mark unavailable prices as missing.

For example, the public [Allbirds women’s collection](https://www.allbirds.com/collections/womens) and [Women’s Tree Breezers product page](https://www.allbirds.com/products/womens-tree-breezers) were two distinct link types found in the homepage markup on December 7, 2026. Use a collection URL as the starting point for a sample and product URLs as row identifiers. The homepage link list alone cannot establish the full catalog size.

## Scan and export the public results

On a confirmed Shopify storefront, open **Products** in WeLookup. Start with **Quick** to see if the available sample answers your question. Use **Full** when you need wider coverage and check the result for truncation or a stopped scan. Choose Products or Collections and review the current filters before exporting CSV. In the demo screenshot, Quick shows six products and three collections. Those figures describe the displayed result.

Save a clean copy of the CSV along with the scan settings. Before relying on summary prices, cross-check selected rows against the public product pages in the same market. Compare the same currency and the same unit across stores.

See the [WeLookup Products product walkthrough](/#product) for the side panel controls.

{% include article-cta.html label=page.cta_label copy=page.cta_copy %}

<figure class="blog-product-screenshot">
  <img src="/blog/assets/images/welookup-products-example.avif" width="840" height="1440" alt="WeLookup Products panel showing Quick mode, product and collection filters, CSV export, and price summaries" loading="lazy">
  <figcaption>WeLookup Products panel captured for the product demo. The example illustrates how to read the interface.</figcaption>
</figure>

## Frequently asked questions

### Is a storefront CSV the same as a merchant export?

A storefront CSV reflects data available from public pages or public catalog responses. For an authorized backup or migration of your own store, use [Shopify's admin product export](https://help.shopify.com/en/manual/products/import-export/export-products).

### Can I calculate a competitor's revenue or stock from this?

Public prices and availability are observations about the storefront. They do not establish units sold, revenue, or warehouse stock. Report visible availability as a snapshot.

### What if products are missing?

Check the market, collection filter, and scan status. Confirm the platform using the [website technology detection guide](/blog/how-to-detect-website-technology/) and check what product data is visible to automated readers with the [Shopify AI readiness checklist](/blog/shopify-ai-readiness/).
