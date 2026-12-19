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

A card that shows one product or collection from your store and links to it.

1. Choose **Product** or **Collection**.
2. Click **Select product** (or **Select collection**) and pick it from your store.
3. Under **Display**, choose what the card shows: **Image**, **Title**, **Price**, and **Button**.
4. Set the **Button label** and the **Card background** and **Card text** colors.

Clicks on the card are counted as **CTA clicks**.

> **Product details are saved with the campaign.** When you pick a product, Splashify saves a copy of its title, image, and price so the popup loads quickly. If you later change the product in Shopify, click the **Refresh product data** button on the element, then **Save** the campaign.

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
