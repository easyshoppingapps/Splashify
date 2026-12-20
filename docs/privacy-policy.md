---
layout: default
title: Privacy Policy
description: "How Splashify collects, uses, and protects your data"
---

[← Back to Home](index)

---

# Privacy Policy

**Last updated: December 20, 2026**

This Privacy Policy describes how **Splashify** ("the App", "we", "us") collects, uses, and retains data when you install and use the App on your Shopify store. By installing the App, you agree to the practices described in this policy.

* TOC
{:toc}

---

## 1. Data We Collect

### 1.1 Merchant Account Data

When you install the App, Shopify provides us with the following store information required to operate the App:

| Data | Purpose |
|------|---------|
| **Shop domain** (e.g., `yourstore.myshopify.com`) | Identifies your store in our database and scopes all data to your account |
| **Shopify access token** | Allows the App to make authenticated API calls on your behalf (e.g., picking products, uploading images, checking the app embed status) |
| **Shopify session data** (state, scope, expiry) | Maintains your authenticated admin session |
| **Store time zone and currency** | Shows dates and schedules in your store's time zone |

We do **not** collect your personal name, email, or payment information through the App installation process.

---

### 1.2 Campaign Content Data

Data you enter when creating or editing campaigns is stored and associated with your shop:

- **Campaigns**: name, status, priority, design settings, display rules (pages, schedule, trigger, frequency, devices), and timestamps
- **Slides and elements**: text, links, colors, layout settings, discount codes you choose to display, countdown end dates, newsletter form wording and customer tags, and the URLs of images you use
- **Product and collection cards**: the Shopify ID, title, URL, image URL, and price of the product or collection you select

Product details are stored as a **snapshot** taken when you add a product or collection to a slide. This is a copy of publicly available catalogue data from your own store, kept so that campaigns load quickly on your storefront without extra API calls.

Images you upload through the App are stored in your own store's **Shopify Files** library, not on our servers.

---

### 1.3 Analytics & Event Data

The App records storefront interactions with your campaigns to measure their performance. This data is **anonymous**. No personally identifiable information (PII) about your customers is collected or stored.

| Event | Data Recorded |
|-------|--------------|
| **Impression, slide view, CTA click, coupon copy, close** | Campaign ID, slide ID (where relevant), event type, screen category (desktop or mobile), timestamp |

That is the complete record. The App does **not** record IP addresses, user agents, session or device identifiers, referrers, or any customer identity. The App does not use any third-party tracking or advertising service on your storefront.

### 1.4 Newsletter Signups

If you add a **Newsletter form** to a campaign, the email address a visitor enters is sent **directly from the visitor's browser to your Shopify store's built-in customer signup**, the same one used by your theme's newsletter form. Shopify creates or updates the customer and records their email marketing consent and the customer tags you set.

The email address is **never sent to, received by, or stored on our servers**, and it is not included in analytics. The customer record is held by Shopify under your store's account, so your own privacy policy and Shopify's terms apply to it. You are responsible for collecting consent in the way the laws that apply to your customers require. The form offers a consent notice or a required consent checkbox for this purpose.

When your store has Shopify's spam protection turned on, signups are checked by **hCaptcha** through Shopify's own integration. That check is provided and controlled by Shopify, not by the App.

### 1.5 Data Stored in the Visitor's Browser

To respect each campaign's **frequency** setting (for example, *Once per day*), the App stores a small amount of data in the visitor's own browser using `localStorage` and `sessionStorage`:

- the ID of each campaign the visitor has seen,
- when they last saw it, and
- for campaigns with a newsletter form, a flag noting that the visitor already subscribed through that campaign (so the form isn't shown to them again). The flag does not contain the email address.

This data never leaves the visitor's browser, is not sent to our servers, and contains no personal information. The App sets **no cookies** on your storefront.

---

### 1.6 Billing Data

Billing is handled entirely by **Shopify's managed pricing system**. The App asks Shopify which plan your shop is subscribed to and its status (for example, trial end date and next billing date), and caches that answer briefly to reduce API calls. The App never receives, processes, or stores your payment card details or financial information.

---

### 1.7 Data We Do NOT Collect

The App does **not** collect or store:

- Customer names, email addresses, or contact information (newsletter signups go directly to Shopify, see section 1.4)
- Customer IP addresses, device identifiers, or browsing history
- Order, checkout, or cart contents
- Payment card details or financial information
- Passwords or authentication credentials beyond Shopify-issued access tokens
- Any data from storefronts where the App is not installed

The App does not request the `read_customers` or `read_orders` permissions and therefore has no technical access to customer or order data.

---

## 2. How We Use Your Data

### 2.1 To Operate the App

- To show your campaigns in the App's admin and editor
- To display your published campaigns on your storefront, on the pages and at the times you choose
- To let you pick products, collections, pages, and images from your store

### 2.2 To Provide Analytics

Event data is aggregated into the statistics shown on the Dashboard and the Analytics page. It is visible only to you, within your store's admin.

### 2.3 To Manage Your Subscription

Subscription status is used to decide whether the App's features are available and whether your campaigns are shown on your storefront.

### 2.4 To Improve the App

Aggregated, anonymized usage patterns may be used internally to improve App features and performance. This analysis is never tied to individual merchants or their customers.

---

## 3. Data Sharing & Third Parties

We do **not** sell, rent, or share your data with third parties for marketing or advertising purposes.

Data may be shared only in the following limited circumstances:

| Recipient | Reason |
|-----------|--------|
| **Shopify** | The App operates within the Shopify platform. Shopify processes and routes API calls, App Proxy requests, webhook events, file storage, and all billing. See [Shopify's Privacy Policy](https://www.shopify.com/legal/privacy). |
| **Hosting / infrastructure providers** | The App's server and database are hosted on cloud infrastructure. Providers are bound by data processing agreements and do not have independent access to your data. |
| **Law enforcement / legal process** | If required by applicable law, court order, or regulatory obligation, we may disclose data to the extent legally required. |

---

## 4. Data Retention

### 4.1 Active Installation

While the App is installed on your store, we retain:

| Data Type | Retention Period |
|-----------|-----------------|
| Session tokens | Until the session expires or you uninstall the App |
| Campaigns, slides, and settings | Until you delete them, or uninstall the App |
| Campaign analytics events | Until you delete the campaign, or uninstall the App |

You may delete any campaign yourself at any time from within the App. Deleting a campaign also permanently deletes its analytics.

If your subscription ends while the App is still installed, your data is kept, but your campaigns are not shown on your storefront until a plan is active again.

### 4.2 After Uninstallation

When you uninstall the App, Shopify revokes the access token and sends the `app/uninstalled` webhook, at which point the App deletes your stored session records and marks your subscription as cancelled.

Shopify then sends the `shop/redact` webhook **48 hours after uninstallation**. On receiving it, the App permanently deletes **all remaining data associated with your shop**:

- All campaigns, slides, and settings
- All product and collection snapshots
- All analytics history
- Your store record and any remaining session records

If you reinstall the App within this window, your campaigns are still there. After it, you start with a clean slate.

Images you uploaded through the App remain in your **Shopify Files** library, which you control. You can delete them from **Content → Files** in your Shopify admin.

### 4.3 Customer Data Requests

Shopify may forward a `customers/data_request` or `customers/redact` webhook on behalf of one of your customers. Because the App stores **no customer personal data of any kind**, there is nothing to return or erase. The App acknowledges these requests and takes no further action.

### 4.4 Before Uninstalling

Analytics history is deleted along with everything else after uninstallation. If you want a record of your campaign statistics, note them down from the Analytics page before you uninstall.

---

## 5. Merchant Rights

### 5.1 Right to Access

You may request a copy of all data we hold associated with your shop domain by contacting us at the support email below. We will provide a response within **30 days**.

### 5.2 Right to Correction

Campaigns can be corrected directly through the App's admin interface at any time. For account-level corrections (for example, a billing status discrepancy), contact our support team.

### 5.3 Right to Deletion

You have the right to request deletion of all your data at any time, without waiting for the automatic post-uninstall purge.

To request immediate deletion:

1. Uninstall the App from your Shopify admin.
2. Contact us at the support address below with your shop domain and a deletion request.
3. We will confirm deletion within **7 business days**.

> **Note:** Deleting your data is irreversible. All campaigns and analytics history will be permanently removed.

### 5.4 Right to Restrict Processing

To stop campaign events being recorded without uninstalling the App, deactivate your campaigns or turn off the Splashify app embed in your theme. With no campaigns showing, no events are generated.

### 5.5 Right to Data Portability

You may request an export of your data in a machine-readable format (JSON or CSV). Contact us at the support address below with your shop domain and export request.

---

## 6. Security

We implement reasonable technical and organizational measures to protect your data:

- All data transmissions between the App, Shopify, and your storefront use HTTPS/TLS
- App Proxy requests are verified as originating from your Shopify storefront, only return campaigns that are published and active for the requesting shop, and only accept analytics events for that shop's own campaigns
- Campaign content is validated and sanitized before it is saved and before it is shown on your storefront
- All records are scoped to a single shop; no data is shared across merchants
- Database access is restricted to application processes only; no public database endpoints are exposed

No system is completely secure. If you believe your account has been compromised, contact us immediately.

---

## 7. Children's Privacy

The App is intended for use by Shopify merchants operating commercial stores. It is not directed at children under the age of 13, and we do not knowingly collect data from children.

---

## 8. Changes to This Policy

We may update this Privacy Policy from time to time. When we do, we will update the "Last updated" date at the top of this page. We encourage you to review this policy periodically. Continued use of the App after changes are posted constitutes your acceptance of the updated policy.

For material changes, we will notify merchants via a banner in the App admin.

---

## 9. Contact

If you have questions, concerns, or requests related to this Privacy Policy, please contact us:

**Email:** joomlageek.com@gmail.com
**Response time:** Within 2 business days

---

[← Back to Home](index)
