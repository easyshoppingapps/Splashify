---
layout: default
title: FAQ & Troubleshooting
description: Common questions, a troubleshooting checklist, and a glossary
---

[← Back to Home](index)

---

# FAQ & Troubleshooting

* TOC
{:toc}

---

## My Campaign Isn't Showing

Work through this checklist from top to bottom. Nearly every case is solved by one of these.

1. **Is your plan or free trial active?** Open **Plan & billing**. If the status isn't **Free trial** or **Active**, campaigns are hidden from your storefront. See [Pricing Plans](billing#what-happens-when-a-plan-is-not-active).
2. **Is the app embed on?** On the Dashboard, **Theme status** should say **Enabled**. If not, click **Enable in theme editor** and then **Save** in the Theme Editor. See [Getting Started](getting-started#step-3--turn-on-the-splashify-app-embed).
3. **Is it on the theme you're viewing?** The app embed is turned on separately for each theme. If you're previewing an unpublished theme, turn it on there too.
4. **Is the campaign published and Active?** On the **Campaigns** page, its status must be **Active**. **Draft** means not published, **Scheduled** means its start date hasn't arrived, and **Expired** means its end date has passed.
5. **Does the page match?** Check the **Pages** column. A campaign set to *Homepage* won't appear on product pages. Check the **Never show on** rules too. See [Display Rules](display-rules#pages).
6. **Have you already seen it?** With *Once per session*, *Once per day*, or *Only once per visitor*, the popup won't show again in the same browser. Test in a **private / incognito window**. See [Frequency](display-rules#frequency).
7. **Is the device right?** A **Desktop only** campaign won't show on a phone, and **Mobile only** won't show on a computer (or a narrow browser window).
8. **Did you wait long enough?** If the trigger is **After a delay**, the popup opens only after that many seconds on the page.
9. **Is another campaign winning?** If several active campaigns match the same page, only the one with the highest **priority** shows. See [Priority](display-rules#priority).
10. **Are you looking in the Theme Editor?** Campaigns don't appear in the Theme Editor unless you tick **Show campaigns in theme editor** in **App embeds → Splashify**.

Still stuck? Contact support through the App Store listing and tell us your store address and the campaign name.

---

## Getting Started

**Do I need to edit my theme code?**
No. Splashify is added with an app embed that you switch on in the Theme Editor. Nothing in your theme code changes, and turning the app embed off removes Splashify from your storefront completely.

**Does Splashify work with my theme?**
Splashify works with any Online Store 2.0 theme, which is any theme that supports app embeds. This includes all current free Shopify themes and most paid themes.

**Will Splashify slow down my store?**
Splashify is built to stay light. On each page it loads a very small script that decides whether a campaign should show. The rest of the popup's code and content only load when a campaign actually needs to appear.

**Does Splashify conflict with my theme's styles?**
Campaigns are displayed in an isolated layer, so your theme's styles don't change how campaigns look, and campaign styles don't affect your theme. Text in campaigns uses your theme's fonts.

---

## Campaigns

**How many campaigns can I create?**
As many as you like, on either plan.

**How many slides can a campaign have?**
Up to 20 slides, each with up to 30 elements.

**Can I run more than one campaign at the same time?**
Yes. Give each campaign its own pages. If two campaigns match the same page, the higher priority one is shown. See [Running several campaigns at once](campaigns#running-several-campaigns-at-once).

**Will visitors ever see two popups at once?**
No. Splashify shows at most one campaign per page view.

**Do changes go live straight away?**
For published campaigns, yes. Changes go live as soon as you click **Save**. Visitors who already have the page open see the update the next time they load a page.

**Can I pause a campaign without losing it?**
Yes. Click **Deactivate** on the Campaigns page, or **Unpublish** in the editor. It goes back to **Draft** and keeps everything, including analytics.

**Can I undo a deleted campaign?**
No. Deleting a campaign is permanent and also deletes its analytics. Deactivate it instead if you might want it back.

**Does the coupon element create a discount?**
No. Create the discount in **Shopify admin → Discounts**, then type the same code into the coupon element.

**What time zone does the countdown use?**
Your store's time zone, the same one used for campaign schedules. Visitors in other time zones see the correct time remaining.

**What happens when a countdown ends?**
It shows your message, stays at zero, or disappears, depending on **After the countdown ends**. The rest of the campaign keeps showing. To stop the campaign itself, set an **End date** in **Display rules → Schedule**. See [Countdown](campaign-editor#countdown).

**Where do newsletter signups go?**
Into your Shopify customer list, subscribed to email marketing and tagged `newsletter` plus any tags you add. Find them in **Shopify admin → Customers**. Splashify doesn't store email addresses. See [How signups work](campaign-editor#how-signups-work).

**Can I connect the newsletter form to Klaviyo, Mailchimp, or another email service?**
The form adds subscribers to Shopify, not directly to another service. Most email marketing apps sync subscribers from your Shopify customer list, so new signups reach them through that sync.

**The newsletter form shows my error message. Why?**
Usually Shopify's spam protection rejected that signup, for example after many test signups from the same device in a short time, or because a browser extension blocked the spam check. Try again later or from another device. Also check that your theme's own newsletter form works, and that spam protection isn't broken by another app. See the testing tip under [Newsletter Form](campaign-editor#newsletter-form).

**I changed a product's price. Why does the product card still show the old price?**
Product cards save a copy of the product details when you add them. Open the campaign, select the product element, click **Refresh**, and click **Save**. See [Product](campaign-editor#product).

**Can I show several products in one campaign?**
Yes. In a **Product** element, click **Select products** and pick up to 12. Then choose **Grid** or **Slider** under **Display layout**. See [Product](campaign-editor#product).

**Can I use custom fonts?**
Campaign text uses your theme's fonts, so your campaigns automatically match your store's branding.

---

## Display & Targeting

**Can I show a campaign on one specific product?**
Yes. In **Display rules → Pages**, choose **Selected pages**, add a **Specific products** rule, and pick the product.

**How do I show a campaign everywhere except the cart?**
Choose **All pages** under **Show on**, then add **Cart page** under **Never show on**.

**Can I target blog posts?**
Yes. Use a **Custom URL path** rule. For example, **Starts with** `/blogs/news` covers every post in the *News* blog.

**Does page targeting work with translated stores?**
Yes. Language prefixes such as `/fr` or `/de` are ignored when matching, so one rule covers every language.

**What time zone does the schedule use?**
Your store's time zone, set in **Shopify admin → Settings → General**.

**How is "mobile" decided?**
Screens narrower than 750 pixels count as mobile. Everything else counts as desktop.

---

## Billing

**Is there a free trial?**
Yes. Every plan starts with a 14-day free trial, and you aren't charged if you cancel before it ends. See [Pricing Plans](billing).

**What happens to my campaigns if I stop paying?**
They stop showing on your storefront but are kept safely. Choose a plan again and they go back live automatically.

**What happens if I uninstall?**
Your subscription is cancelled. Your data is kept for 48 hours, so a quick reinstall keeps your work. After that, it's permanently deleted.

---

## Accessibility

**Are campaigns accessible?**
Splashify follows common accessibility practices:

- Keyboard focus moves into the popup when it opens and returns to the page when it closes.
- Visitors can navigate slides with the keyboard and close the popup with `Esc` (if enabled).
- Visitors with **Reduce motion** turned on see the popup without animations.

You can help by adding **alt text** to images, using the right heading levels (H1, H2, H3), and choosing text and background colors with good contrast.

---

## Glossary

| Term | Meaning |
|---|---|
| **Campaign** | A full-screen or centered popup made of one or more slides, plus its display rules |
| **Slide** | One screen within a campaign. Visitors move between slides by scrolling, swiping, or clicking |
| **Element** | A building block on a slide: heading, text, image, button, spacer, coupon, product cards (one or several, as a grid or slider), countdown, or newsletter form |
| **Countdown (element)** | A live timer on a slide that counts down to a date you choose |
| **Newsletter form** | An email signup form on a slide that adds subscribers to your Shopify customer list |
| **Template** | A ready-made campaign you can start from and customize |
| **App embed** | The switch in the Theme Editor (**App embeds → Splashify**) that adds Splashify to your storefront |
| **Display rules** | The settings that decide where, when, how often, and on which devices a campaign appears |
| **Trigger** | When the popup opens: immediately or after a delay |
| **Frequency** | How often the same visitor can see a campaign |
| **Priority** | A number from 0 to 100 that decides which campaign shows when several match the same page |
| **Countdown notification** | A small corner message that counts down until a delayed popup opens |
| **Impression** | One opening of a campaign popup on your storefront |
| **CTA click** | A click on a button or product card in a campaign ("call to action") |
| **CTR** | Click-through rate: CTA clicks ÷ impressions |

---

[← Back to Home](index)
