---
layout: default
title: Campaign Editor
description: Build slides, add elements, preview your campaign, and publish it
---

[← Back to Home](index)

---

# Campaign Editor

The campaign editor is where you design a campaign. It opens whenever you create a campaign or click a campaign's name on the Campaigns page.

* TOC
{:toc}

---

## The Editor at a Glance

![Campaign editor layout](./images/campaign-editor-layout.svg)

| Area | What it does |
|---|---|
| **A. Header** | Campaign name, status, undo / redo, the Desktop / Mobile preview switch, and the **Save** and **Publish** buttons |
| **B. Slides** | Every slide in the campaign. Add, select, reorder, duplicate, and delete slides |
| **C. Preview** | A live preview of the selected slide, exactly as visitors will see it |
| **D. Properties** | Settings in three tabs: **Slide**, **Design**, and **Display rules** |

> **Tip:** The editor works best on a laptop or desktop screen. On smaller screens the three areas stack vertically.

---

## The Header

- **Campaign name.** Click the name at the top-left to rename the campaign (up to 120 characters). Only you see the name. It's used in the app and in Analytics.
- **Status badge.** Shows **Draft**, **Active**, **Scheduled**, or **Expired**. See [Campaign statuses](campaigns#campaign-statuses).
- **Unsaved changes.** This badge appears when you've made changes you haven't saved yet.
- **Undo / Redo.** Step backwards and forwards through your changes.
- **Desktop / Mobile.** Switch the preview between a desktop and a phone-sized screen.

### Keyboard shortcuts

| Action | Mac | Windows |
|---|---|---|
| Save | `Cmd` + `S` | `Ctrl` + `S` |
| Undo | `Cmd` + `Z` | `Ctrl` + `Z` |
| Redo | `Shift` + `Cmd` + `Z` | `Ctrl` + `Y` |

When your cursor is inside a text field, Undo and Redo apply to that field's text.

---

## Working With Slides

A campaign has **1 to 20 slides**. The **Slides** panel on the left shows a thumbnail of each one.

### Adding a slide

Click **Add slide** and choose a starting point:

| Slide type | What you get |
|---|---|
| **Hero** | A full background image with a large heading, a short text, and a button |
| **Content (image + text)** | A split layout with an image on one side and a heading, text, and button on the other |
| **Promotion (coupon)** | A bold colored slide with a heading, text, a discount code, and a button |
| **Blank** | An empty slide with only a heading |

The slide type is just a starting point. You can change the layout and add or remove elements afterwards.

### Selecting a slide

Click a slide thumbnail to show it in the preview and edit it in the **Slide** tab. Moving between slides inside the preview (with the arrows, dots, or mouse wheel) also selects that slide.

### Reordering slides

Drag a thumbnail up or down, or use its **Move up** / **Move down** arrow buttons.

### Duplicating a slide

Click a slide's **Duplicate** button. The copy, named *"[slide name] (copy)"*, is placed right after the original.

### Deleting a slide

Click a slide's **Delete** button and confirm. You can bring it back with **Undo** (`Cmd`/`Ctrl` + `Z`) until you leave the editor. A campaign always keeps at least one slide.

---

## The Slide Tab

The **Slide** tab edits the slide that's currently selected.

### Slide name

A label for the slide, such as *"Introducing"* or *"Shop the look"*. It's only visible to you in the editor.

### Layout

![Stacked and Split layouts](./images/slide-layouts.svg)

Choose the **Type**:

**Stacked.** Your elements sit in a single column on top of the slide's background.

| Setting | What it does |
|---|---|
| **Content position** | Where the content sits on the slide. Click one of the nine squares (top-left, center, bottom-right, and so on) |
| **Content width** | How wide the content column is, as a percentage of the slide (20–100%) |
| **Padding** | Space between the edge of the slide and the content, set for each side |
| **Gap between elements** | Space between each element |

**Split.** An image fills one side of the slide and your elements sit on the other.

| Setting | What it does |
|---|---|
| **Media image** | The image shown on the media side |
| **Media side (desktop)** | Put the image on the **Left** or **Right** |
| **Media side (mobile)** | On phones, the slide stacks. Put the image on the **Top** or **Bottom** |
| **Media width** | How much of the slide the image takes up (30–70%) |
| **Content position** | Align the content to the **Top**, **Center**, or **Bottom** of its side |
| **Padding** / **Gap between elements** | Same as Stacked |

### Background

| Setting | What it does |
|---|---|
| **Background color** | The slide's base color |
| **Background image** | An optional full-bleed image behind the content |
| **Overlay color** / **Overlay opacity** | A color layer over the background image. Use a dark overlay to make white text easier to read |

### Elements

The **Elements** list shows everything on the slide, from top to bottom. A slide can have up to **30 elements**.

- **Add an element:** click **Add element** and choose a type.
- **Edit an element:** click it in the list. Its settings open below.
- **Reorder:** drag it, or use the **Move up** / **Move down** arrows.
- **Duplicate** or **Delete:** use the buttons on the element's row.

---

## Element Types

### Heading

A title for the slide.

| Setting | What it does |
|---|---|
| **Text** | The heading text (up to 300 characters) |
| **Level** | **H1**, **H2**, or **H3**. Use H1 for the main heading of a hero slide, and H2 or H3 elsewhere. This helps screen readers and doesn't change the size, which you set under [Style](#style-settings-for-every-element) |

### Text

A paragraph of rich text. The toolbar offers **Bold**, **Italic**, **Underline**, **Link**, and **Bulleted list**. Links must start with `/`, `https://`, `mailto:`, or `tel:`.

### Image

An image inside the content area, such as a product shot or a logo.

| Setting | What it does |
|---|---|
| **Image** | See [Adding images](#adding-images) |
| **Width** | Image width as a percentage of the content column (5–100%) |
| **Aspect ratio** | **Original**, **Square (1:1)**, **Standard (4:3)**, or **Wide (16:9)** |
| **Corner radius** | Rounds the image's corners |

### Button

A call-to-action button. Clicks are counted as **CTA clicks** in [Analytics](analytics).

| Setting | What it does |
|---|---|
| **Label** | The button text, such as *Shop now* |
| **Link** | Where the button goes. Use a store path like `/collections/sale` or a full `https://` URL |
| **Open in a new tab** | Opens the link in a new browser tab |
| **Size** | **Small**, **Medium**, or **Large** |
| **Full width** | Stretches the button across the content column |
| **Background** / **Text** | Button colors |
| **Corner radius** | From square corners to a fully rounded "pill" |

### Spacer

Empty vertical space between elements. Set its **Height** in pixels.

### Coupon

Shows a discount code with a **copy** button, so visitors can copy it in one tap. Copies are counted as **Coupons copied** in [Analytics](analytics).

| Setting | What it does |
|---|---|
| **Discount code** | The code to display, such as `SAVE20` |
| **Copy button label** | The button text, such as *Copy code* |
| **Copied label** | The text shown after copying, such as *Copied!* |
| **Border** | **Dashed** or **Solid** |
| **Background** / **Text** | Coupon colors |

> **Important:** Splashify only *displays* the code. Create the discount first in **Shopify admin → Discounts**, then enter exactly the same code here.

### Product

Shows one or more products (or collections) from your store as cards that link to them. Show a single featured product, or several at once in a **grid** or a **slider**.

**Products or collections**

1. Click **Select products** and search for products in your store. Select as many as you want, **up to 12**, and click **Select**.
   To show collections instead, click **Select collections**. One element shows either products or collections, not both.
2. Cards appear in the order you picked them. To change the selection later, click **Edit products** (or **Edit collections**). To remove one item, click its delete button.

**Display layout**

When **2 or more** items are selected, choose how they are shown:

| Setting | What it does |
|---|---|
| **Layout** | **Grid** shows the cards in rows and columns. **Slider** shows them in one row that visitors scroll through |
| **Columns (desktop)** / **Columns (mobile)** | For **Grid**: how many columns (1–4 on desktop, 1–2 on mobile). If the space is too narrow, such as in a split layout, the grid uses fewer columns so cards stay readable |
| **Cards per view (desktop)** / **(mobile)** | For **Slider**: how many cards are visible at once |

- **Slider:** visitors move through the cards with the **previous / next arrows**, or by **swiping** on phones and trackpads. Arrows hide at the start and end, and when all cards already fit. On phones, the edge of the next card peeks in to show there is more.
- **Swiping in a slider campaign:** if your campaign also uses horizontal slides, swiping over the product slider scrolls the products first. Once the last product is reached, the next swipe moves to the next slide.
- **A single item** is always shown as one card, without grid or slider controls.

**Card**

1. Choose what each card shows: **Image**, **Title**, **Price**, and **Button**.
2. Set the **Button label** and the **Card background** and **Card text** colors. These apply to every card, so all cards look the same. Long titles are shortened to two lines in a grid or slider so cards stay aligned.

Clicks on any card's button are counted as **CTA clicks**.

> **Product details are saved with the campaign.** When you pick products, Splashify saves a copy of each title, image, and price so the popup loads quickly. If you later change a product in Shopify, click **Refresh** on the element, then **Save** the campaign. Products that were deleted from your store are removed from the element when you refresh.

> **Tip:** For a fullscreen campaign, 3–4 columns on desktop and 2 on mobile work well for a grid. Use the slider when you have many products and want to keep the slide short.

### Countdown

A live timer that counts down to a date and time you choose, in days, hours, minutes, and seconds. Use it to create urgency for flash sales, launches, and limited-time offers.

**Countdown**

| Setting | What it does |
|---|---|
| **Ends on** | The date and time the countdown reaches zero. Times are in your **store's time zone**, shown under the field |

If the date has already passed, a warning appears and the preview shows what visitors see after the countdown ends.

**Display**

| Setting | What it does |
|---|---|
| **Format** | **Boxes** (each unit in its own box), **Inline** (numbers separated by a character such as `:`), or **Text** (a compact line such as *2d 4h 10m 5s*) |
| **Units** | Turn **Days**, **Hours**, **Minutes**, and **Seconds** on or off. Hidden units roll into the next visible one. For example, with days turned off, 2 days and 4 hours shows as **52** hours |
| **Show labels** | Shows a label under (or after) each number. Edit each label, for example *Days* or *d* |
| **Two-digit numbers** | Shows **05** instead of **5** |
| **Separator** | **Inline** format only. The character between numbers (up to 3 characters) |

**Countdown style**

| Setting | What it does |
|---|---|
| **Numbers** / **Labels** | Colors of the numbers and the labels |
| **Box** / **Box corner radius** | **Boxes** format only. The box color (transparency supported) and how rounded its corners are |
| **Spacing between units** | Space between each unit, in pixels |
| **Label size** | Label size as a percentage of the number size (20–100%) |

The size of the numbers comes from **Custom font size** in the element's [Style](#style-settings-for-every-element) settings, with separate desktop and mobile sizes. On phones the spacing tightens automatically, and the units wrap onto a second line if they don't fit.

**After the countdown ends**

| Option | What visitors see |
|---|---|
| **A message** | The countdown is replaced by your message, such as *This offer has ended.* |
| **The countdown at zero** | The timer stays on the screen showing zeros |
| **Nothing (hide the countdown)** | The countdown disappears from the slide |

The switch happens on its own, even if the visitor is watching the popup when the timer reaches zero.

> **Tip:** The countdown element only changes what the timer shows. To stop the whole campaign from appearing after the sale ends, also set an **End date** under [Display rules → Schedule](display-rules). The *Flash sale* template does this for you.

> **Not the same as the countdown notification.** The [countdown notification](display-rules#countdown-notification) is a small corner message that counts down the seconds until a *delayed popup* opens. The Countdown element is part of a slide and counts down to a date you choose.

### Newsletter Form

An email signup form with an email field and a submit button. Signups are added to your store's **Shopify customer list**, subscribed to email marketing, so you can email them with **Shopify Email** or any marketing app that uses your Shopify customers.

**Form**

| Setting | What it does |
|---|---|
| **Field label** | Text shown above the email field. Leave it empty to show only the placeholder. Screen readers still read a label either way |
| **Placeholder** | Hint text inside the empty field, such as *Enter your email* |
| **Button text** | The submit button text, such as *Subscribe* |
| **Button text while sending** | Shown while the signup is being sent, such as *Subscribing…* |

**Messages**

| Setting | When it's shown |
|---|---|
| **Success** | After a successful signup. It replaces the form |
| **Error** | When Shopify couldn't save the signup. The visitor can try again |
| **Invalid email** | When the email address isn't valid. Nothing is sent until it's fixed |

**Consent and privacy**

| Setting | What it does |
|---|---|
| **Marketing consent** | **Show a notice under the form** (small print), **Require a checkbox** (the visitor must tick it before subscribing), or **No consent text** |
| **Notice text** / **Checkbox text** | The consent wording, for example *By subscribing you agree to receive marketing emails. You can unsubscribe at any time.* |
| **Message when not checked** | **Checkbox** only. Shown if the visitor tries to subscribe without ticking the box |
| **Customer tags** | Comma-separated tags added to each new subscriber in Shopify, for example `popup, spring-sale`. The tag `newsletter` is always added |

> **Important:** You're responsible for collecting consent in the way the privacy laws that apply to your customers require. For example, many stores selling in the EU use **Require a checkbox**.

**Form style**

| Setting | What it does |
|---|---|
| **Layout** | **Side by side** (field and button on one row) or **Stacked**. Side by side stacks automatically on phones |
| **Size** | **Small**, **Medium**, or **Large** field and button |
| **Maximum width** | The widest the form can get, in pixels (200–900) |
| **Field background** / **Field text** / **Border** / **Border width** | Email field colors and border |
| **Field corner radius** / **Button corner radius** | From square corners to a fully rounded "pill" |
| **Button background** / **Button text** | Button colors |
| **Success text** / **Error text** | Colors of the messages |

The text size comes from **Custom font size** in the element's [Style](#style-settings-for-every-element) settings.

#### How signups work

- **Shopify stores the email, not Splashify.** The form sends the email directly to your store's built-in newsletter signup, the same one your theme's footer newsletter form uses. Shopify creates the customer, or updates the existing one, and records their email marketing consent. Splashify never receives or stores the address.
- **Spam protection.** If your store uses Shopify's spam protection (hCaptcha), the form uses it automatically. Most visitors never see a challenge. If Shopify asks a visitor to prove they're human, they're taken to Shopify's challenge page, and the signup completes after it.
- **No duplicate signups.** The button is disabled while a signup is being sent. After a visitor subscribes, they see your success message instead of the form if the campaign shows again in the same browser.
- **Finding subscribers.** In **Shopify admin → Customers**, filter by **Email subscription status** or by your customer tag.

> **Testing tip:** The preview never sends real signups. Submit the form in the preview to see your success message. To test a real signup, publish the campaign and use the form on your storefront. Many signups from the same device in a short time can trigger Shopify's spam protection and show your error message. If that happens, wait a while or test from another device.

---

## Style Settings for Every Element

Each element has a **Style** section:

| Setting | What it does |
|---|---|
| **Alignment** | Left, Center, or Right |
| **Custom font size** | Set separate **Desktop size** and **Mobile size** values, in pixels |
| **Font weight** | Light, Regular, Medium, Semibold, Bold, or Extra bold |
| **Text color** / **Background color** | Element colors |
| **Margin** | Space outside the element, set for each side |
| **Custom padding** | Space inside the element, set for each side |

Colors use hex codes like `#1a1a1a`. You can also choose them with the color picker. Text uses your theme's fonts.

---

## Adding Images

Every image field (background images, split media images, and Image elements) offers three ways to add an image:

- **Select from Files.** Pick an image already in **Shopify admin → Content → Files**.
- **Upload.** Upload an image from your computer. Supported formats are **JPEG, PNG, GIF, and WebP**, up to **10 MB**. The image is stored in your Shopify Files library and served from Shopify's fast CDN.
- **Image URL.** Paste the address of an image. It must start with `https://`.

Then:

- **Set the focal point.** Click the most important part of the image, such as a face or the product. When the image is cropped to fit different screen sizes, that point stays in view.
- **Alt text.** Describe the image for visitors who use screen readers, for example *"Model wearing the linen summer dress"*.
- **Fit.** **Cover** fills the whole area and may crop the edges. **Contain** shows the whole image and may leave empty space around it.

> **Tip:** For full-screen backgrounds, use landscape images at least **1920 px wide**, and check the **Mobile** preview to make sure the focal point works on a tall phone screen.

---

## The Preview

The center of the editor shows a live preview of the selected slide on a mock storefront. Every change you make appears immediately.

- Switch between **Desktop** and **Mobile** in the header.
- Move between slides inside the preview using the same arrows, dots, and mouse wheel visitors will use.
- When a [countdown notification](display-rules#countdown-notification) is on, switch between **Popup** and **Countdown** to preview each. Click **Replay** to play it again.
- **Auto close is disabled in the preview**, so the popup doesn't close while you're editing.
- **Countdowns tick live** in the preview, so you can see exactly what visitors will see.
- **Newsletter forms never send real signups** from the preview. Submitting shows your success message for a few seconds, then the form resets. Entering an invalid email shows your *Invalid email* message.

---

## Saving and Publishing

| Button | What it does |
|---|---|
| **Save** | Saves your changes. If the campaign is published, the changes go live on your storefront right away |
| **Publish** / **Save and publish** | Saves and publishes the campaign. It becomes **Active**, or **Scheduled** if it has a future start date |
| **Unpublish** | Returns the campaign to **Draft** and removes it from your storefront. Unsaved edits stay in the editor |

While you have unsaved changes, Shopify's **save bar** appears at the top of the admin. If you try to leave the page, you're asked to save or discard first. Click **Discard** to go back to the last saved version.

### Fixing problems before saving

Splashify checks your campaign as you work. If something needs fixing, for example a missing campaign name, a link that doesn't start with `/` or `https://`, or an end date before the start date, you'll see:

- a red banner listing the problems when you try to save. Click a problem to jump straight to it.
- a red number on the **Slide**, **Design**, or **Display rules** tab that contains the problem.

Fix each one, then click **Save** again.

---

[← Back to Home](index)
