---
layout: default
title: Analytics
description: Track impressions, clicks, and the performance of every campaign
---

[← Back to Home](index)

---

# Analytics

Splashify records what happens when visitors see your campaigns, so you can tell which campaigns get attention and which ones turn that attention into clicks.

**Analytics is anonymous.** Splashify never records who a visitor is. See [What is recorded](#what-is-recorded) and the [Privacy Policy](privacy-policy).

* TOC
{:toc}

---

## Key Metrics

| Metric | What it counts |
|---|---|
| **Impressions** | How many times a campaign popup **opened** on your storefront |
| **Slide views** | How many times a slide was shown, including the first slide. A visitor who opens a 3-slide campaign and reads to the end creates 3 slide views |
| **CTA clicks** | Clicks on a **Button** element or a **Product** card inside a campaign |
| **Click-through rate (CTR)** | CTA clicks ÷ impressions, as a percentage. 50 CTA clicks from 1,000 impressions is a 5% CTR |
| **Coupons copied** | How many times a visitor copied a discount code from a **Coupon** element |
| **Closes** | How many times a visitor closed the popup (close button, overlay click, or `Esc`), or it closed automatically |

---

## The Analytics Page

Open **Analytics** in the Splashify navigation.

### Date range

Use the **Date range** menu in the top-right corner to choose **Last 7 days**, **Last 30 days** (default), or **Last 90 days**. All numbers on the page update to match.

### Overview

Five tiles show totals across all your campaigns for the selected range: **Impressions**, **Slide views**, **CTA clicks**, **Click-through rate**, and **Coupons copied**.

### Daily chart

Below the tiles, a chart shows **Impressions** and **CTA clicks** for each day in the range. Days with no activity are shown as zero, so gaps are easy to spot. Hover over (or tap) the chart to see the exact numbers for a day.

> **Note:** The chart groups activity by calendar day in **UTC** (Coordinated Universal Time). If your store is in a different time zone, activity late in your evening or early in your morning may appear on the neighboring day.

### Campaign performance

A table lists **every campaign**, sorted by impressions from highest to lowest:

| Column | What it shows |
|---|---|
| **Campaign** | The campaign name. Click it to open the campaign in the editor |
| **Impressions** | Popup opens |
| **Slide views** | Slides shown |
| **CTA clicks** | Button and product card clicks |
| **CTR** | CTA clicks ÷ impressions |
| **Coupons copied** | Discount codes copied |
| **Closes** | Times the popup was closed |

---

## Analytics on the Dashboard

The [Dashboard](onboarding#the-dashboard) shows a quick summary for the **last 7 days**: Impressions, CTA clicks, Click-through rate, and Coupons copied, plus the daily chart and your **Top campaigns** (up to five campaigns with the most impressions). Click **View full analytics** to open the Analytics page.

---

## How to Read Your Results

**Compare impressions with your traffic.** If a campaign targets your homepage but gets very few impressions, check its [display rules](display-rules). A strict frequency such as *Only once per visitor*, a narrow device setting, or a higher-priority campaign on the same pages could be holding it back.

**Slide views per impression shows how far visitors get.** Divide slide views by impressions. For a 4-slide campaign, a result close to 4 means most visitors see every slide. A result close to 1 means most visitors leave after the first slide, so try a stronger opening slide, or move your call-to-action earlier.

**CTR shows whether the offer works.** A low CTR with healthy slide views usually means the message is being read but the offer or button isn't compelling. Try a clearer button label, a stronger offer, or a product card.

**Coupons copied measures interest in an offer.** For a sale campaign, compare coupon copies with impressions. You can see actual discount usage in **Shopify admin → Discounts** and in your Shopify sales reports.

**Closes relative to impressions.** If almost every impression is followed quickly by a close, and CTA clicks are low, the campaign may be showing too early or too often. Try a longer delay or a less frequent display.

**Test one change at a time.** [Duplicate](campaigns#duplicating-a-campaign) a campaign, change one thing (the headline, the offer, the delay), and run the versions at different times or on different pages to compare.

---

## What Is Recorded

Each event records only:

- which campaign (and, where relevant, which slide) it belongs to,
- the event type (impression, slide view, CTA click, coupon copy, or close),
- whether the screen was desktop- or mobile-sized,
- the time.

Splashify does **not** record names, email addresses, IP addresses, order details, or any other information that identifies a visitor.

---

## Good to Know

- **Only live storefront activity is counted.** Previews in the Splashify campaign editor are never counted.
- **Your own visits count.** When you view your storefront to test a campaign, those impressions and clicks are recorded like any other visitor's. If you turned on **Show campaigns in theme editor**, popups shown in the Theme Editor are counted too.
- **Deleting a campaign deletes its analytics.** To keep the numbers, [deactivate](campaigns#activating-and-deactivating-publishing-and-pausing) the campaign instead.
- **Duplicated campaigns start at zero.** Analytics are not copied.
- **Ad blockers and privacy tools** can sometimes stop events from being sent, so your numbers may be slightly lower than the true total.
- **Sales attribution is not included.** Splashify counts clicks, not orders. Use Shopify's reports and discount usage to measure sales.

---

[← Back to Home](index)
