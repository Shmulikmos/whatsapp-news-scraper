# Shopify Fundraiser (crowdfunding campaign page)

A Kickstarter-style donation page for an Online Store 2.0 Shopify theme (e.g. Dawn).
It shows a goal, a progress bar, a donor count, preset amounts plus an "other amount"
list, campaign story, updates and FAQ. The amount raised and the donor count update
**automatically** from the donation product's inventory — no app, no Shopify Flow required.

Three versions are included:

| Folder | Language | Layout | Preset amounts |
| --- | --- | --- | --- |
| [`english/`](english/) | English, Israeli tax wording (Section 46) | left-to-right | 50 / 100 / 250 / 500 |
| [`english-us/`](english-us/) | English, US tax wording (501(c)(3), EIN) | left-to-right | 50 / 100 / 250 / 500 |
| [`hebrew/`](hebrew/) | Hebrew | right-to-left | 50 / 180 / 360 / 1000 |

Each language folder contains:

- `crowdfunding-campaign.liquid` — the theme section (paste into a new section).
- `donation-product-import.csv` — creates the donation product with 42 amounts (10–50,000).
- `SETUP.txt` — the setup steps for that language.
- `preview-desktop.png`, `preview-mobile.png` — campaign-layout previews with sample data.
- `preview-simple-desktop.png`, `preview-simple-mobile.png` — the simple donation-page layout.
- `editor-warnings.png` — example of the yellow setup notes shown only in the theme editor.

`english-us/` also has `general-donation-product-import.csv`, a second product for the general
donation page, and its `SETUP.txt` covers the US tax wording, the general donation page and Easify.

The section has two layouts, chosen with **Page layout** in its settings: **Campaign**
(goal + progress bar + story + FAQ) and **Simple donation** (just the amount choices and
any app fields — a plain Donate page). See "General (simple) donation page" below.

**[`MANUAL.md`](MANUAL.md)** is the full operations manual: Israeli legal requirements
(accessibility, privacy, anti-spam, tax receipts, amuta law, payments), the complete
execution runbook, accessibility/security checklists, and how the automatic total works.
Its legal section covers Israel only; the US notes are in [`english-us/SETUP.txt`](english-us/SETUP.txt).

**[`EASIFY.md`](EASIFY.md)** covers the Easify Product Options app: what it offers, how to add
its fields to either page, and what to test.

## Standalone donation page

[`donation-page/`](donation-page/) holds a separate section, `donation-page.liquid`, for a plain
Donate page: a title, a picture or YouTube clip, a description, the amounts, an "other amount" list
and a donate button. It contains none of the campaign code and can be installed on its own or next
to the campaign section. The two language versions are for two separate stores.

| Folder | Language | Wording | First four amounts (the buttons) |
| --- | --- | --- | --- |
| [`donation-page/english/`](donation-page/english/) | English, left-to-right | United States: 501(c)(3), EIN, $ | 50 / 100 / 250 / 500 |
| [`donation-page/hebrew/`](donation-page/hebrew/) | Hebrew, right-to-left | Israel: section 46, ע״ר, ₪ | 50 / 180 / 360 / 1000 |

Each folder has the section, `general-donation-product-import.csv` (a donation product at
`/products/donate`), `SETUP.txt` and previews.

The page is driven by the product it is opened on, so one template serves any number of donation
products and each is edited in Shopify admin:

- **Title**: the product's title.
- **Picture or clip**: the product's first media item, a picture or a YouTube/Vimeo video.
- **Description**: the product's description.
- **Amounts**: the product's variants. The first four are the buttons and the rest go to the
  "other amount" list. A variant whose name is not just its amount shows that name under it.

The section settings can replace the title, picture, video and description on every product. The
buttons can instead come from "Donation amount" blocks with a title and a text, which gives the
same look as the campaign section's **Simple donation** layout. The tax note and the organization
line are shown under the donate button.

**Monthly gifts.** With the "Monthly giving" block added, a product that has a subscription plan
offers "One-time" and "Monthly". The page always opens on One-time. A monthly gift is added to the
cart with its plan (`selling_plan`) and sent on to payment; the charging each month is done by a
subscription app such as Shopify Subscriptions, and needs a payment provider that Shopify accepts
for subscriptions (Shopify Payments, PayPal Express, Authorize.net, or Stripe for some stores).

---

## How it works (the mechanism)

- The **donation product** has one variant per amount, each priced at its amount
  (a $180 donation is one unit of the "$180" variant). Checkout shows a single line
  item at the real price — no cart-quantity hack, no store-wide cart-limit change.
- Every variant has **Track quantity** on, quantity **0**, and **Continue selling when
  out of stock** ticked. Each donation lowers that variant's quantity by one.
- The page computes **amount raised = Σ (units sold × price)** and **donor count =
  number of donations**, in Liquid, on the server. A negative quantity (e.g. −10 on the
  $180 variant) means ten donations of $180 — it is the counter, not an error.
- Offline donations (cash, bank transfer) are added by hand in the theme editor
  (**Goal & progress → Offline / manual amount** and **Offline / manual donors**).

---

## Step-by-step installation (English)

Paths assume the English version; for Hebrew use the files in `hebrew/`.

### A. Create the donation product
1. If a `Donation` product from an earlier attempt exists, delete it.
2. **Products → Import → Add file**, choose `english/donation-product-import.csv`,
   then **Upload and preview → Import products**.
   Do not open and re-save the CSV in Excel (it can corrupt the encoding).
3. Open the new **Donation** product. Spot-check a few amounts: the **Price** is right,
   the **Available** quantity is **0**, and (click a variant → **Inventory**)
   **Track quantity** and **Continue selling when out of stock** are both ticked, with
   **Charge tax** off. To check all at once: select all variants → **Open bulk editor**
   → add those columns.
4. Add a product image with alt text. Delete amounts you don't want, or add your own
   with **Add variant** (same inventory/tax settings).

### B. Add the page code
5. **Online Store → Themes → ⋯ → Edit code → Sections → Add a new section**, named
   `crowdfunding-campaign`.
6. Delete the starter content, paste all of `english/crowdfunding-campaign.liquid`, **Save**.

### C. Create the product page template
7. **Online Store → Themes → Customize.** In the page selector at the top choose
   **Products → Create template**; name it `campaign`, based on **Default product**.
8. In that template hide every existing section (eye icon), then **Add section →
   Crowdfunding campaign**.
9. In the section settings: **Donations → Donation product → Donation**. **Save**.
10. In the admin: **Products → Donation → Theme template → `campaign` → Save**.
11. Open `yourstore.com/products/campaign`.

### D. Configure the campaign (theme editor)
12. **Campaign:** title, subtitle, image or video, registration number, location, story.
13. **Goal & progress:** target and end date (`YYYY-MM-DD`). Leave **Amount raised comes
    from** and **Donor count comes from** on **Automatic**.
14. **Donation amount** blocks (×4): set the amount (must equal one of the product's
    prices — otherwise a yellow editor note appears and visitors don't see it), a title,
    and what it funds. Tick **Highlight as most popular** on one.
15. **Updates** / **FAQ**: write your own. Keep the tax-credit note only if it applies.
16. **Currency symbol** (Donations section) defaults to `$` — set it to match your store
    currency. The amounts themselves follow the store's currency format
    (**Settings → General → Change currency formatting**).
17. **Save.** Add the product to the menu: **Content → Menus → Main menu → Add menu item
    → Link → Products → Donation**.

### E. Test (real cards, before launch)
18. Without paying: choose the largest amount and click donate — the payment page must
    show **one item, quantity 1**, at that amount. Go back, pick another from the "other
    amount" list — the payment page shows only that amount.
19. Donate the smallest amount with a real card. Within a minute the page shows it raised
    and 1 donor; the product's quantity for that amount shows **−1**.
20. Refund with **Restock** ticked — the page returns to its previous total.

> **Status:** the section passes Shopify's `theme-check` linter (no errors) and an
> automated browser test suite against a simulated store. It has **not** run inside a live
> Shopify store — steps 18–20 are the real test.

---

## General (simple) donation page

The same section doubles as a standing **Donate** page — no campaign goal or progress bar.
In the section settings set **Page layout → Simple donation**. It keeps the 4 amount buttons,
the "other amount" list and any app (Easify) fields, and hides the goal, progress bar, story,
updates and FAQ.

To build one:
1. Use the same `Donation` product. Create a **second** product template (e.g. `donate`):
   **Online Store → Themes → Customize → Products → Create template** → add **Crowdfunding
   campaign**, and set **Page layout = Simple donation**. (Or set it on the `campaign` template
   if you only want the simple page.)
2. Point a product at it: **Products → Donation → Theme template → donate**, then share
   `yourstore.com/products/<handle>`.
3. **Easify fields:** in the section, **Add block → Apps → Easify**. Build the Easify option set
   on that product with **information-only** fields (dedication name, "in memory of", a message,
   ID number for the receipt, an "anonymous" checkbox, a fund/designation dropdown).

Easify also needs its app embed switched on and saved (**Customize → App embeds → Easify Product
Options**), and its fields reach order emails only after you add Easify's snippet. Steps, plans and
a test checklist are in [`EASIFY.md`](EASIFY.md).

> **Running both pages at once.** A product can use only one theme template, and a general page
> built on the campaign product adds its gifts to the campaign total. To have a campaign page and
> a general donation page live together, give the general page its own product:
> `english-us/general-donation-product-import.csv` creates "General Donation" at
> `/products/donate` (steps 21–26 in [`english-us/SETUP.txt`](english-us/SETUP.txt)).

**Keep the amount on the product's fixed-price variants, not on Easify.** The variants give one
clean line item and a clean receipt; Easify only adds the extra fields. Shopify can't charge a
freely typed price natively, so pricing a donation *through* Easify (a "type any amount" add-on)
shows up as a quantity or a separate fee line at checkout — avoid it for tax receipts. When an
Easify block is present the section automatically adds the donation to the cart (then goes to
payment) so the Easify fields are saved on the order.

## Changing amounts later

Once an amount has donations, **do not delete it or change its price** — its past
donations would drop out of the total. Add a new variant instead. Full details and the
"what moves the total" table are in [`MANUAL.md`](MANUAL.md).
