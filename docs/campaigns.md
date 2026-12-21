---
layout: default
title: Campaigns
description: Create, activate, duplicate, organize, and delete campaigns
---

[← Back to Home](index)

---

# Campaigns

A **campaign** is one full-screen popup made of one or more slides, together with the rules that decide where and when it appears. You can create as many campaigns as you like and run several at the same time on different pages.

* TOC
{:toc}

---

## The Campaigns Page

Open **Campaigns** in the Splashify navigation to see every campaign you've created.

| Column | What it shows |
|---|---|
| **Campaign** | The campaign name (click it to open the editor) and how many slides it has |
| **Status** | Draft, Scheduled, Active, or Expired (see [Campaign statuses](#campaign-statuses)) |
| **Pages** | A summary of where the campaign appears, such as *Homepage* or *All pages (except Cart page)* |
| **Priority** | A number from 0 to 100. Higher wins when several campaigns match the same page |
| **Schedule** | The start and end date, or *Always* if there is no schedule |
| **Created** | When the campaign was created |
| **Last modified** | When the campaign was last saved |
| **Actions** | Edit, Activate / Deactivate, Duplicate, and Delete |

All dates are shown in your store's time zone (set in **Shopify admin → Settings → General**).

> **Tip:** A blue banner at the top of the page reminds you to turn on the Splashify app embed. Once you've done it, click **×** to dismiss the banner.

---

## Campaign Statuses

| Status | Meaning | Visible on storefront? |
|---|---|:---:|
| **Draft** | Not published. You can edit it freely. | No |
| **Scheduled** | Published, but its start date is in the future. It goes live automatically at the start date. | Not yet |
| **Active** | Published and within its schedule (or has no schedule). | Yes |
| **Expired** | Published, but its end date has passed. | No |

> **Note:** "Active" means the campaign *may* show. Whether a visitor actually sees it also depends on its [display rules](display-rules) (pages, device, frequency) and its [priority](display-rules#priority).

To run an **Expired** campaign again, open it, change or clear the **End date** in **Display rules → Schedule**, and click **Save**.

---

## Creating a Campaign

1. Click **Create campaign** on the Dashboard or the Campaigns page.
2. Pick a starting point and click **Use this template**.
3. The [Campaign Editor](campaign-editor) opens with your new campaign saved as a **Draft**.

### Templates

Templates are fully editable. You can change every slide, color, and setting afterwards.

Templates are grouped by purpose. Each template card shows badges for the special elements it uses, such as **Countdown**, **Newsletter**, or **Coupon**.

#### Showcase and promotions

| Template | What it is |
|---|---|
| **Blank campaign** | A single empty hero slide |
| **Product launch** | A bold, vertical story that introduces a new product in three slides (*Introducing*, *Features*, *Shop*) |
| **New collection** | A horizontal lookbook with arrows and dots (*Collection intro*, *Look 1*, *Look 2*) |
| **Seasonal sale** | A single promotion slide with a discount code and a copy button |
| **Brand story** | Your brand's story across vertical full-screen chapters (*Our beginning*, *Our values*, *Join us*) |
| **Feature highlights** | Key product benefits, one per slide. Designed for product pages |

#### Long-form splash pages

Ten-slide, fullscreen stories with sample copy and colors written for a specific store category. Use the **Store category** menu to show only the templates for your store. Each type comes in 8 versions: Fashion & apparel, Home & garden, Beauty & personal care, Food & beverage, Health & wellness, Electronics & gadgets, Jewelry & accessories, and Sports, fitness & outdoor.

| Template | What it is |
|---|---|
| **New product launch** | Ten vertical slides: *Introducing*, *Our story*, *The reveal*, two feature slides, *Details*, *How to*, *Reviews*, *Launch offer* (discount code) and *Shop* (product grid). Shows once per visitor on the homepage |
| **New collection** | Ten horizontal slides: *Collection intro*, *The story*, *What makes it*, three category edits, *Featured products*, *Signature piece*, *Early access* (newsletter form) and *Shop the collection*. Shows once a day on the homepage and collection pages |
| **Lookbook** | Ten photo-led vertical slides: *Cover*, *Editor's note*, five looks, *Details*, *Shop the look* (product grid) and *Shop now*. Shows once per visitor on the homepage after 5 seconds |

> **Add your photos and products.** Long-form templates come with empty image slots (each with suggested alt text) and empty product grids. Until you fill them, the storefront shows the slide color in place of a photo and hides an empty product grid. Replace the sample product names, prices, reviews and discount codes with your own before publishing.

#### Countdowns

| Template | What it is |
|---|---|
| **Flash sale** | A 48-hour sale with a boxed countdown, a discount code, and a button. The campaign's end date matches the countdown, so it stops showing when the sale ends |
| **Product launch countdown** | A split layout with room for a product photo and a countdown to launch day |
| **Limited-time offer** | A compact centered popup with an inline *hours : minutes : seconds* timer, for offers such as free shipping. Shows on product and collection pages |
| **Holiday shipping deadline** | Two slides: a countdown to the last day for holiday delivery, then a holiday discount code |

#### Email signup

| Template | What it is |
|---|---|
| **Newsletter signup** | A clean, centered signup form. Opens after 8 seconds, once per visitor |
| **Welcome offer** | A split layout inviting first-time visitors to subscribe for a discount |
| **VIP early access** | Two vertical slides: the benefits of joining, then a signup form with a required consent checkbox |
| **Blog subscriber** | A compact signup for readers. Shows only on blog pages (`/blogs/*`) after 15 seconds |

#### Countdown + email signup

| Template | What it is |
|---|---|
| **Launch waitlist** | A countdown to a product drop plus a *Notify me* form |
| **Black Friday VIP** | Three slides: a countdown to the sale, an early-access signup, and a bonus code for existing subscribers |
| **Seasonal drop alert** | A split layout with a compact text countdown and a *Remind me* form |

> **Tip:** Templates come with sample text and colored backgrounds, plus suggested display rules. For example, *Feature highlights* targets all product pages and *Seasonal sale* shows on every page except the cart. Add your own images and wording, and check the **Display rules** tab before publishing.

> **Countdown templates start in the future.** Their countdowns are set a few days to a few weeks ahead of the moment you create the campaign, so they never start out ended. Set the real date in the Countdown element (and the campaign's end date, if you use one) before publishing.

> **Email signup templates** come with sample customer tags (for example `waitlist` or `vip`) and consent text. Review both before publishing. See [Newsletter Form](campaign-editor#newsletter-form).

---

## Editing a Campaign

Click a campaign's name, or the **Edit** button, to open it in the [Campaign Editor](campaign-editor). Changes to a published campaign go live on your storefront as soon as you click **Save**.

---

## Activating and Deactivating (Publishing and Pausing)

You can publish or pause a campaign from the Campaigns page without opening it:

- **Activate** publishes the campaign. Depending on its schedule it becomes **Active**, **Scheduled**, or **Expired**.
- **Deactivate** pauses the campaign by returning it to **Draft**. It disappears from your storefront right away, but nothing is lost: its slides, settings, and analytics are kept.

You can do the same from inside the editor with **Publish** and **Unpublish**. See [Campaign Editor](campaign-editor#saving-and-publishing).

---

## Duplicating a Campaign

Click the **Duplicate** icon (two overlapping squares) on a campaign's row. Splashify creates a copy called *"[name] (copy)"* with the same slides, design, display rules, and priority. The copy is always created as a **Draft** and starts with no analytics.

Duplicating is a quick way to:

- reuse a design for a new promotion,
- create a variation of a campaign for different pages,
- experiment without touching the live version.

---

## Deleting a Campaign

1. Click the **Delete** icon (trash can) on the campaign's row.
2. Confirm by clicking **Delete** in the dialog.

> **Warning:** Deleting a campaign permanently removes it **and its analytics**. This can't be undone. If you only want to stop it from showing, use **Deactivate** instead.

---

## Running Several Campaigns at Once

You can publish many campaigns at the same time, each with its own pages, schedule, and rules. For example:

- a *Welcome* campaign on the **Homepage**,
- a *Feature highlights* campaign on **specific product pages**,
- a *Sale* campaign on **all collection pages**, scheduled for the weekend.

Splashify never shows two popups on top of each other. On each page view it checks every published campaign and shows **at most one**:

![How Splashify picks a campaign](./images/campaign-selection.svg)

If more than one campaign is eligible, the one with the **highest priority** wins. If priorities are equal, the **most recently updated** campaign wins. Set the priority in **Display rules → Priority**. See [Display Rules](display-rules#priority).

### Organizing your campaigns

- **Use clear names.** For example *"BFCM 2026 – Homepage"* or *"Linen collection – Lookbook"*. The name is only visible to you.
- **Use priority on purpose.** Give time-limited promotions a higher priority than evergreen campaigns, so a sale temporarily takes over and the evergreen campaign returns automatically when the sale ends.
- **Use schedules.** Prepare seasonal campaigns in advance and let them start and stop on their own.
- **Check the Pages column.** It's the fastest way to spot two campaigns competing for the same page.

---

[← Back to Home](index)
