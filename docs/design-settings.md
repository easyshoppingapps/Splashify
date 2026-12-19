---
layout: default
title: Design Settings
description: Popup size, close button, animations, slide navigation, and auto close
---

[← Back to Home](index)

---

# Design Settings

The **Design** tab in the [Campaign Editor](campaign-editor) controls how the popup as a whole looks and behaves: its size, how visitors close it, how it animates, and how visitors move between slides. These settings apply to **every slide** in the campaign.

* TOC
{:toc}

---

## Modal

| Setting | What it does |
|---|---|
| **Size** | **Fullscreen** covers the whole screen. **Centered** shows a box in the middle of the page with your store visible behind it |
| **Max width** / **Max height** | The largest size of the centered box, in pixels (width 280–1600, height 240–1200). Only used with **Centered** |
| **Corner radius** | Rounds the corners of the centered box (0–48 px). Only used with **Centered** |
| **Modal background** | The color behind your slides |
| **Page overlay color** / **Page overlay opacity** | The tinted layer that covers your store behind a centered popup. An opacity of 0 is fully transparent and 1 is solid |
| **Close when the overlay is clicked** | Visitors can close the popup by clicking outside it |
| **Close with the Esc key** | Visitors can close the popup by pressing `Esc` |

> **On phones**, a centered popup fills almost the whole screen, with a small margin, so your content has room to breathe.

---

## Close Button

| Setting | What it does |
|---|---|
| **Show close button** | Shows or hides the close button |
| **Position** | **Top right** or **Top left** |
| **Style** | **Icon** (×), **Icon in circle**, or **Text** |
| **Icon color** / **Button background** | The close button's colors |
| **Size** | 24–56 px |

> **Tip:** Always give visitors an easy way out. If you hide the close button, keep **Close with the Esc key** and **Close when the overlay is clicked** on, or set up [auto close](#auto-close). Popups that are hard to close frustrate shoppers.

---

## Animation

| Setting | Options |
|---|---|
| **Entrance** | How the popup appears: **Fade**, **Slide up**, **Zoom**, or **None** |
| **Exit** | How the popup disappears: **Fade**, **Slide down**, **Zoom**, or **None** |
| **Duration** | How long the animation takes, in milliseconds (100–2000). 400 ms feels quick and smooth |

> **Note:** Visitors who have turned on **Reduce motion** in their device's accessibility settings see the popup without animations. This is intentional. If animations don't play while you're testing, check that setting on your own computer.

---

## Navigation

These settings control how visitors move from one slide to the next. They only matter when a campaign has more than one slide.

| Setting | What it does |
|---|---|
| **Direction** | **Vertical** moves through slides up and down, like scrolling a page. **Horizontal** moves left and right, like a carousel |
| **Transition** | How long the move between slides takes, in milliseconds (200–2000) |
| **Easing** | The feel of the movement: **Smooth**, **Ease**, or **Ease in-out** |
| **Arrows** | Shows previous / next arrow buttons |
| **Dots** | Shows a dot for each slide. Visitors can click a dot to jump to that slide |
| **Slide counter** | Shows the current position, such as *2 / 5* |
| **Loop** | After the last slide, continue to the first one again |
| **Mouse wheel** | Visitors can scroll with the mouse wheel or trackpad to change slides |
| **Touch swipe** | Visitors can swipe on phones and tablets to change slides |
| **Keyboard** | Visitors can use the arrow keys, `Page Up` / `Page Down`, and `Home` / `End` to change slides |

> **Tip:** Vertical navigation suits story-style campaigns (*Product launch*, *Brand story*). Horizontal suits lookbooks and galleries (*New collection*).

---

## Auto Close

Automatically close the popup without the visitor doing anything.

| Setting | What it does |
|---|---|
| **Close automatically** | **Never**, **After a number of seconds** (counted from when the popup opens), or **After the last slide** (counted from when the visitor reaches the last slide) |
| **Seconds** / **Seconds on the last slide** | How long to wait before closing (1–600 seconds) |
| **Pause while the visitor interacts** | The timer pauses while the visitor is moving the pointer, tapping, or using the keyboard inside the popup, and resumes about 3 seconds after they stop. This way the popup doesn't close while they're reading or about to click |

Auto close is turned off in the editor preview, so the popup doesn't disappear while you're working. Test it on your storefront.

---

[← Back to Home](index)
