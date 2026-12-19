---
layout: default
title: Display Rules
description: Choose where, when, how often, and on which devices a campaign appears
---

[← Back to Home](index)

---

# Display Rules

The **Display rules** tab in the [Campaign Editor](campaign-editor) decides **who sees a campaign, where, and when**. Every campaign has its own rules, so you can run different campaigns on different pages at the same time.

* TOC
{:toc}

---

## How Splashify Decides What to Show

Every time a visitor opens a page on your store, Splashify checks each **published** campaign against its rules, in this order:

![How Splashify picks a campaign](./images/campaign-selection.svg)

1. **Pages.** Is this page one of the campaign's pages, and not excluded?
2. **Schedule.** Is it currently between the campaign's start and end date?
3. **Device.** Does the campaign target this visitor's device?
4. **Frequency.** Is the visitor allowed to see it again yet?
5. **Priority.** If several campaigns pass every check, the one with the highest priority is shown.

**At most one campaign is shown per page view.**

---

## When to Show

### Trigger

| Option | What happens |
|---|---|
| **Immediately** | The popup opens as soon as the page loads |
| **After a delay** | The popup opens after the number of seconds you set in **Delay** (1–300) |

New campaigns open **after a 3-second delay** by default. A short delay lets visitors see your page first, which usually feels less intrusive than an instant popup.

### Frequency

How often the same visitor can see this campaign:

| Option | What it means |
|---|---|
| **On every page view** | Every time a matching page loads. Use with care, because it can annoy shoppers |
| **Once per session** | Once per browsing session. The campaign can show again after the visitor closes the tab and comes back later. *(Default)* |
| **Once per day** | At most once every 24 hours |
| **Only once per visitor** | Only once, ever, in that browser |

Frequency is tracked **per campaign**, so seeing one campaign doesn't stop a visitor from seeing a different one later. It's remembered in the visitor's browser, so a visitor who switches devices or clears their browser data may see the campaign again.

> **Testing tip:** After you've seen a campaign once, it may not show again in the same browser. To test it again, use a **private / incognito window**, or temporarily set the frequency to **On every page view**.

### Devices

| Option | Shown on |
|---|---|
| **Desktop and mobile** | All screens *(default)* |
| **Desktop only** | Screens 750 px wide or wider (laptops, desktops, most tablets in landscape) |
| **Mobile only** | Screens narrower than 750 px (phones) |

> **Tip:** You can build a phone-optimized version of a campaign by [duplicating](campaigns#duplicating-a-campaign) it. Set the original to **Desktop only** and the copy to **Mobile only**, then adjust the copy's design.

---

## Countdown Notification

When a popup opens **after a delay**, you can show a small message in a bottom corner of your store while visitors wait, such as *"A special offer will appear in 5s"*. The number counts down live, and the message disappears when the popup opens.

| Setting | What it does |
|---|---|
| **Display countdown notification** | Turns the notification on or off for this campaign |
| **Notification text** | The message (up to 160 characters). Type `{seconds}` where the remaining seconds should appear, for example `Your exclusive offer arrives in {seconds}s` |
| **Position** | **Bottom left** or **Bottom right** |
| **Background** / **Text** | Notification colors |
| **Corner radius** | 0–32 px |

Good to know:

- The notification is only available when **Trigger** is **After a delay**. It never shows for popups that open immediately.
- Visitors can dismiss the notification with its **×** button. The popup still opens on time.
- The notification doesn't block anything on your page. Visitors can keep browsing while it counts down.
- If the campaign can't be shown after all (for example, the visitor leaves the page), the notification disappears quietly.
- While you edit the notification, the editor preview switches to **Countdown** so you can see it. Click **Popup** to go back to your slides.

---

## Pages

### Show on

| Option | What it means |
|---|---|
| **All pages** | Every page of your online store |
| **Selected pages** | Only the pages that match at least one of your rules |

New campaigns start with **Selected pages → Homepage**.

When you choose **Selected pages**, click **Add rule** and choose one of these:

| Rule | Matches |
|---|---|
| **Homepage** | Your store's home page |
| **All product pages** | Every product page |
| **All collection pages** | Every collection page |
| **Cart page** | The cart page |
| **Specific products** | Only the products you pick. Click **Select products** to open the product picker; you can pick several |
| **Specific collections** | Only the collections you pick. Click **Select collections** |
| **Specific pages** | Only the Shopify pages you pick (from **Online Store → Pages**, such as *About us* or *Contact*). Click **Select pages**, then search and tick the pages |
| **Custom URL path** | Any page whose address matches a path you type (see [below](#custom-url-paths)) |

You can add as many rules as you need. The campaign appears on a page if **any** rule matches. For example, *Homepage* + *Specific collections: Summer* shows the campaign on the homepage and on the Summer collection page.

To change the selection later, click **Edit products**, **Edit collections**, or **Edit pages** on the rule. To remove a rule, click its delete button.

### Never show on (exclusions)

Add rules under **Never show on** to keep the campaign off certain pages, even if they match **Show on**. Exclusions always win. For example:

- **Show on:** All pages. **Never show on:** Cart page.
- **Show on:** All product pages. **Never show on:** Specific products: *Gift card*.

### Custom URL paths

Use a custom URL path for pages that don't fit the other rules, such as blog posts, search results, or groups of pages.

1. Choose **Custom URL path**.
2. Type the **Path**. It must start with `/`. Don't include your domain.
3. Choose how to **Match** it:

| Match | Example path | Matches | Doesn't match |
|---|---|---|---|
| **Is exactly** | `/pages/about-us` | `/pages/about-us` | `/pages/about-us-team` |
| **Starts with** | `/blogs/news` | `/blogs/news`, `/blogs/news/summer-tips` | `/blogs/newsletter` |
| **Matches (\* wildcard)** | `/blogs/*/sale` | `/blogs/news/sale`, `/blogs/tips/sale` | `/blogs/news/sale-2026` |

Splashify treats paths consistently so you don't have to worry about small differences:

- Upper and lower case are treated the same.
- Query strings (`?variant=123`) and `#anchors` are ignored.
- A trailing slash doesn't matter. `/pages/faq/` is the same as `/pages/faq`.
- Language prefixes are removed for you. If your store has translated URLs such as `/fr/pages/about-us`, a rule for `/pages/about-us` matches every language.

> **Tip:** The asterisk `*` stands for "any text", including slashes. `/collections/*` matches every collection page **and** every product page viewed inside a collection (such as `/collections/summer/products/linen-shirt`).

### Summary

Below the page rules, a **Summary** line describes in plain words where the campaign will appear. The same summary is shown in the **Pages** column on the [Campaigns page](campaigns#the-campaigns-page).

---

## Schedule

Optionally choose when the campaign starts and stops.

| Setting | What it does |
|---|---|
| **Start date** | The date and time the campaign goes live. Leave empty to start as soon as it's published |
| **End date** | The date and time it stops. Leave empty to run with no end date |

- Times are in **your store's time zone**, which is shown above the fields. You can change it in **Shopify admin → Settings → General**.
- Times can be set in 30-minute steps.
- Click **Clear** under a date to remove it.
- The end date must be after the start date.

The schedule only applies once the campaign is **published**:

| Situation | Status |
|---|---|
| Published, start date in the future | **Scheduled**. It goes live automatically |
| Published, between start and end (or no dates) | **Active** |
| Published, end date has passed | **Expired**. It stops showing automatically |

> **Tip:** Prepare a holiday campaign weeks ahead. Set its dates, give it a higher priority than your everyday campaign, and publish it. It takes over on the start date and steps aside on the end date, with no need to remember to switch anything.

---

## Priority

**Priority** is a number from **0 to 100**. It only matters when two or more active campaigns match the same page for the same visitor.

- The campaign with the **highest** priority is shown.
- If priorities are equal, the **most recently updated** campaign is shown.
- Campaigns that don't win are simply not shown on that page view. They still show on other pages where they're the best match.

**Example:**

| Campaign | Pages | Priority |
|---|---|:---:|
| Welcome offer | All pages | 10 |
| Black Friday sale (scheduled Nov 27–30) | All pages | 50 |
| Linen collection lookbook | Specific collections: *Linen* | 30 |

- On the **Linen** collection page during Black Friday, visitors see the **Black Friday sale** (50 beats 30 and 10).
- On the **Linen** collection page in December, visitors see the **Linen lookbook** (30 beats 10).
- On the **homepage** in December, visitors see the **Welcome offer**, the only campaign that matches.

---

[← Back to Home](index)
