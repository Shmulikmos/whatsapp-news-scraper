# Fundraising Page on Shopify — Step-by-Step Manual

Nov 26, 2026 · @Shmulik

This manual takes the amuta from an empty Shopify store to a live fundraising page with a goal and progress bar, meeting Israeli accessibility, privacy, anti-spam, tax-receipt and payment-security rules. It is a practical guide, not legal advice: have your accountant and a lawyer sign off on the items marked as legal before launch.

## Before you start

Have these six things ready before you build anything; most of the legal risk sits here, not in the page design.

| Item | Why it matters | Who |
| --- | --- | --- |
| Valid אישור ניהול תקין | Donors, payment providers and the Tax Authority check it; an expired one blocks section 46 receipts | Management |
| Section 46 approval (if you have one) and its expiry date | Lets donors claim the tax credit; the page may only promise a tax credit while it is valid | Accountant |
| A payment provider that allows donations in Israel | Shopify Payments is not offered to Israeli stores, so you need an approved third-party gateway | Treasurer |
| A receipts process (קבלות לתרומה) | Every donation needs a donation receipt, issued and reported the way the Tax Authority requires | Accountant |
| A named accessibility coordinator (רכז נגישות) | Their name and contact go in the accessibility statement | Management |
| A privacy contact and a written privacy policy | Required when you collect donor names, emails, phones and addresses | Management + lawyer |

Also decide: the campaign goal (₪), the end date, the preset donation amounts, and whether you will add offline donations (cash, bank transfer) to the total by hand.

## Mandatory requirements (Israel)

Seven sets of rules apply to an amuta collecting donations online; the two with the biggest exposure are accessibility (up to ₪50,000 without proof of harm) and the digital reporting of every section 46 receipt (mandatory since 1 January 2026).

| Area | Rule | What you must do | Risk if missed |
| --- | --- | --- | --- |
| Accessibility | Equal Rights for Persons with Disabilities — Service Accessibility Regulations 2013, reg. 35 | Whole site at IS 5568 level AA; publish an accessibility statement with a named coordinator. An exemption may apply if annual turnover is ₪1M or less — check before relying on it | Lawsuits with damages up to ₪50,000 without proof of harm |
| Privacy | Privacy Protection Law, Amendment 13 (in force 14 Aug 2025) + Data Security Regulations 2017 | Tell donors at collection what you collect, why, who receives it and their rights (privacy policy + notice at checkout); secure the donor database; limit access | Administrative fines by the Privacy Protection Authority |
| Anti-spam | Communications Law s.30A | Newsletter, email, SMS or WhatsApp appeals only with express prior opt-in (box unticked by default); label appeals "בקשת תרומה"; an easy unsubscribe in every message | Up to ₪1,000 per message without proof of harm |
| Tax receipts | Income Tax Ordinance s.46 + Tax Authority digital donation reporting | Issue a receipt for every donation; since 1 Jan 2026 report every donation and cancellation to the Tax Authority (through linked accounting software or its online app), each receipt with its reporting number. Donors get a 35% credit above ₪207 a year (2026). Promise a tax credit only while approval is valid | Donors lose the credit; risk to the s.46 approval |
| Amuta law | Amutot Law + Registrar's proper-management guidance | Name every donor who gave ₪20,000 or more in a year in the annual report (unless the Registrar approved confidentiality); report foreign state-entity donations quarterly | Risk to ניהול תקין |
| Shopify rules | Shopify fundraising policy + Acceptable Use Policy | Show the amuta's name, address, phone and registration number on the site; describe the purpose truthfully; keep documents ready if Shopify asks | Store suspended |
| Payments | PCI DSS (Shopify is Level 1 certified); Shopify Payments not offered in Israel | Use an Israeli third-party gateway that permits donations; take card details only through checkout; vet any app or pixel that runs on checkout | Fraud, chargebacks, gateway termination |

The 14-day cancellation right for online purchases most likely does not apply to a donation, which is a gift rather than a sale; publish your own refund policy anyway and ask your lawyer to confirm.

## Execution runbook — from zero to live

Work top to bottom and tick each box; the campaign goes live at step 59. The build itself (phases 2 and 4–7) can be done in an afternoon; the approvals in phases 1, 3 and 8 take days to weeks, so start them in parallel. Each phase ends with a check — do not start the next phase until it passes.

**Phase 1 — Decisions and paperwork**

- [ ] 1\. Confirm אישור ניהול תקין is valid; note the section 46 approval number and expiry date (if you have one).
- [ ] 2\. Decide: campaign target (₪), start and end dates, the 4 highlighted amounts and what each funds, and which other amounts to offer.
- [ ] 3\. Write the content: title, one-line subtitle, the story (what, why, how the money is used), 3–5 FAQ answers including your real refund policy.
- [ ] 4\. Prepare media: one main photo (1600×900 px) with a Hebrew description for alt text, or a YouTube video with Hebrew captions.
- [ ] 5\. Name an accessibility coordinator and a privacy contact (name, phone, email).
- [ ] 6\. Ask the accountant to set up the receipts process: a receipt for every donation, reported to the Tax Authority.
- [ ] 7\. Ask a lawyer to prepare: privacy policy, terms of use, refund policy, accessibility statement text, newsletter consent wording.

Check: decisions written down, accountant and lawyer working.

**Phase 2 — Store foundations**

- [ ] 8\. Create the Shopify store with an organization email; choose a plan that allows third-party payment gateways. (Existing store: start at step 11.)
- [ ] 9\. Settings → Store details: amuta legal name, registration number, address, phone, email; currency ILS; time zone Jerusalem.
- [ ] 10\. Settings → Languages: Hebrew as default.
- [ ] 11\. Settings → Users and permissions: two-step login for the owner; staff with only the permissions they need.
- [ ] 12\. Settings → Domains: connect the domain; confirm the padlock (https) shows.
- [ ] 13\. Online Store → Themes: use an Online Store 2.0 theme (e.g. Dawn); click ⋯ → Duplicate to keep a backup copy.

Check: the store opens on your domain in Hebrew with https. No cart or checkout setting needs changing: every donation is one item, quantity 1.

**Phase 3 — Payments**

- [ ] 14\. Sign with an Israeli payment gateway that supports Shopify; get written confirmation it accepts donations for an amuta.
- [ ] 15\. Settings → Payments: connect it; turn on two-step login in the gateway; payouts to the amuta bank account only.
- [ ] 16\. Connect the receipts system to the gateway or Shopify, as the accountant set up.

Check: a ₪1 test payment succeeds and is refunded.

**Phase 4 — The donation product**

- [ ] 17\. Keep the file `donation-product-import.csv` as it is; do not open and re-save it in Excel, which can break the Hebrew and the ₪ sign. If a תרומה product from an earlier attempt exists, delete it first.
- [ ] 18\. Products → Import → Add file → choose the file → Upload and preview → Import products. It creates one product, "תרומה", with 42 amounts from ₪10 to ₪50,000. Each amount is a variant at its real price, not taxed, not shipped, with quantity tracked at 0 and Continue selling when out of stock.
- [ ] 19\. Open the product. Add the image with alt text and a short description. Delete amounts you do not want; to add one, click Add variant and give it the amount as its price, Track quantity on, Continue selling when out of stock ticked, Charge tax off, Physical product off.
- [ ] 20\. Search engine listing → check the URL handle is `campaign`. The page address is yourstore.com/products/campaign.

Check: open three amounts at random — the price is right, the quantity is 0 and Continue selling when out of stock is ticked. If the import fails, create the product by hand: one option named "סכום" with a variant per amount, set up as in step 19.

**Phase 5 — Install the campaign page**

- [ ] 21\. Online Store → Themes → ⋯ → Edit code → Sections → Add a new section, name `crowdfunding-campaign`.
- [ ] 22\. Delete everything in the new file, paste the full contents of `crowdfunding-campaign.liquid`, Save.
- [ ] 23\. Online Store → Themes → Customize. In the page selector at the top choose Products → Create template; name it `campaign`, based on Default product.
- [ ] 24\. In the new template hide every existing section (eye icon), such as Product information and Related products. Click Add section → Crowdfunding campaign. In its settings: Donations → Donation product → תרומה. Save.
- [ ] 25\. Products → תרומה → Theme template → `campaign` → Save.
- [ ] 26\. Optional, Easify Product Options: in the theme editor open the Crowdfunding campaign section → Add block → Apps → the Easify block; Save. In Easify create an option set for the תרומה product with information fields only (dedication name, message, ID number for the receipt), nothing with a price: the amounts come from the product's own prices. With an app block in the section, the donation is added to the cart and then goes to payment, so the app's fields are saved.

Check: yourstore.com/products/campaign shows the campaign layout with your amounts.

**Phase 6 — Configure the page (theme editor)**

- [ ] 27\. Read the yellow setup notes above the amounts, if any: they flag a highlighted amount with no matching price, or an amount without quantity tracking. Only you see them, never visitors.
- [ ] 28\. Campaign: title, subtitle, image or video (+ video title), registration number, location, story.
- [ ] 29\. Goal & progress: target; Amount raised comes from → Automatic; Donor count comes from → Automatic; end date (YYYY-MM-DD); goal-reached message.
- [ ] 30\. Donations: Show the "other amount" list on; Smallest amount to offer; After clicking donate → Automatic. Leave Also allow a freely typed amount off.
- [ ] 31\. Donation amounts: edit the 4 blocks — the amount (it must equal one of the product's prices), a title, what it funds; tick Highlight as most popular on one.
- [ ] 32\. Updates: add a first update (launch message). FAQ: replace the sample answers with yours.
- [ ] 33\. Notes: keep the section 46 sentence only if approval is valid; check the receipt note.
- [ ] 34\. Colors: keep the defaults or use brand colors that pass a 4.5:1 contrast check.
- [ ] 35\. Save. Content → Menus (in older admins: Online Store → Navigation): open Main menu and add the תרומה product; add a banner or button on the home page.

Check: on a phone, choosing ₪180 and choosing ₪250 from the "סכום אחר" list both change the button total.

**Phase 7 — Automatic progress** — details in "Automatic progress updates" below

- [ ] 36\. Nothing to build: the amount raised and the donor count come from the product's quantities. Confirm no yellow note about Track quantity or Continue selling remains.
- [ ] 37\. Donations already collected offline: type their total in Offline / manual amount and their number in Offline / manual donors (theme editor → Goal & progress).

Check: comes in Phase 9, with real donations.

**Phase 8 — Legal pages, consent and accessibility**

- [ ] 38\. Settings → Policies: paste the lawyer-approved privacy policy, refund policy and terms of use.
- [ ] 39\. Pages → add "הצהרת נגישות" with the standard met, test date, known gaps and the coordinator's contact.
- [ ] 40\. Content → Menus → Footer menu: privacy, terms, refunds, accessibility statement, contact. Footer text: amuta name and number.
- [ ] 41\. Settings → Checkout: marketing sign-up box unticked by default; consent text from the lawyer.
- [ ] 42\. Go through the Accessibility checklist below on the campaign page and checkout.
- [ ] 43\. Go through the Security checklist below.

Check: every footer link works; both checklists fully ticked.

**Phase 9 — Testing (live store, real cards)**

- [ ] 44\. Without paying: choose ₪1,000 and click לתרום. You land on the payment page with one item, תרומה ₪1,000, quantity 1. Go back and choose ₪250 from the "סכום אחר" list: the payment page shows only ₪250, not ₪1,250.
- [ ] 45\. Donate the highlighted ₪50 on a phone, and ₪36 from the list on a computer. Both orders appear in Shopify and in the gateway.
- [ ] 46\. Each donor gets a confirmation email and a valid receipt; the receipts are reported to the Tax Authority.
- [ ] 47\. Within a minute or two the page shows ₪86 and 2 donors; on the product, the ₪50 and ₪36 amounts each show quantity −1.
- [ ] 48\. Buy a different store product in a separate order: the campaign total does not change.
- [ ] 49\. Refund the ₪36 donation with Restock ticked: the page drops to ₪50 and 1 donor; the receipt is cancelled.
- [ ] 50\. Select "סכום אחר" without choosing an amount and click לתרום: a Hebrew error appears and the payment page does not open.
- [ ] 51\. Complete one donation with keyboard only, and one with a screen reader (NVDA or VoiceOver).
- [ ] 52\. Check page speed (PageSpeed Insights) and the WhatsApp/Facebook link preview.
- [ ] 53\. Clean up: refund the remaining tests with Restock ticked, then check every amount's quantity is back to 0 (Products → Inventory, filter by תרומה).

Check: all tests pass; the page shows ₪0 plus any real offline amount.

**Phase 10 — Launch**

- [ ] 54\. Get written sign-off from the accountant (receipts, VAT) and lawyer (policies, consent).
- [ ] 55\. Update the accessibility statement date.
- [ ] 56\. Remove any store password (Online Store → Preferences).
- [ ] 57\. Prepare launch messages — only to people who opted in; label them "בקשת תרומה" with an unsubscribe link.
- [ ] 58\. Post the first update on the page.
- [ ] 59\. Launch: share yourstore.com/products/campaign.

**Phase 11 — While the campaign runs** — see "After launch" below

- [ ] 60\. Daily in week 1: compare the page total with the orders of the תרומה product.
- [ ] 61\. Weekly: add new offline donations to Offline / manual amount and Offline / manual donors; post an update.
- [ ] 62\. Monthly: reconcile Shopify, gateway payouts, receipts and the page total.
- [ ] 63\. At the end date: post a thank-you update with the final total.

## Automatic progress updates

The amount raised and the donor count update by themselves, with nothing extra to build. Every donation is one unit of the amount that was chosen, and Shopify lowers that amount's quantity by one. The page adds up units sold × price across all amounts, plus the offline numbers you type in. This was tested with sample numbers against a simulated store, not inside a live store, so the ₪86 test in Phase 9 is the real proof.

**What must stay true**

- Every amount (variant) of the תרומה product: Track quantity on, Continue selling when out of stock ticked, Charge tax off, Physical product off.
- Each highlighted amount on the page equals the price of one variant.
- Nobody "corrects" the negative quantities during the campaign: −10 on the ₪180 amount means ten donations of ₪180.
- Once donations have come in, do not delete or re-price an amount: its past donations would vanish from the total or be revalued. Add a new amount instead.

**What moves the total**

| Event | Effect on the page | What to do |
| --- | --- | --- |
| Online donation | Plus the amount and one donor, usually within a minute or two | Nothing |
| Refund with Restock ticked, or a cancelled order with restock | Minus the amount and one donor | Nothing |
| Refund without restock | No change | Products → תרומה → raise that amount's quantity by 1 |
| Offline donation (cash, bank transfer, check) | No change | Theme editor → Goal & progress → Offline / manual amount and Offline / manual donors |
| Order awaiting payment (bank deposit and other manual methods) | Counted when the order is created | Hide manual payment methods during the campaign, or cancel unpaid orders with restock |
| Discount code used on a donation | Counted at the full amount | Do not create discounts that apply to the תרומה product |

To start a new campaign, set every amount's quantity back to 0 (Products → Inventory, filter by תרומה).

**Changing the amounts**

- Highlighted amounts: edit the Donation amount blocks in the theme editor. Each must match the price of a variant; if it does not, the amount is hidden from visitors and a yellow note in the editor says so.
- The "סכום אחר" list: every other variant, sorted by price. Add or delete variants on the product; Smallest amount to offer hides the low ones.
- To stop offering an amount that already has donations, untick Continue selling when out of stock on it. It stays in the count and can no longer be chosen.

**How the donor reaches payment**

Clicking לתרום opens the payment page directly with one item, the chosen amount at quantity 1. The store's cart is not used, so a donor who goes back and picks another amount is never charged for both. The exception is an app block inside the section (such as Easify): then the donation is added to the cart and sent on to payment so the app's fields are saved, and donations left in the cart from an earlier attempt are removed when the donor returns to the page.

**Optional: a freely typed amount**

Shopify cannot charge a typed amount by itself, so this option works only as units of ₪1: a typed ₪275 is sent as 275 units, shows on the payment page as a quantity, and needs Settings → Checkout → Advanced preferences → Add-to-cart limit turned off or raised. A typed amount that matches one of your prices is sent as that amount, quantity 1. To turn it on, add a variant priced ₪1 to the product (set up like the others) and tick Also allow a freely typed amount. Typed donations add to the amount raised but not to the donor count.

## Accessibility checklist

The whole site, not just the fundraiser page, must meet the Israeli standard (IS 5568, based on WCAG AA); an accessibility plugin or overlay alone does not make a site compliant. Tick each item on desktop and on a phone.

**Content and language**

- [ ] Page language is Hebrew (`lang="he"`, `dir="rtl"`); any English passage is marked `lang="en"`.
- [ ] One H1 per page, headings in order (H1 → H2 → H3), no skipped levels.
- [ ] Every informative image has Hebrew alt text; decorative images have empty alt.
- [ ] Link and button text makes sense on its own ("לתרום עכשיו", not "לחץ כאן").
- [ ] Videos have Hebrew captions; nothing autoplays with sound; any carousel can be paused.

**Visual design**

- [ ] Text contrast at least 4.5:1 (3:1 for large text and for the progress bar against its track). Check the accent color with a contrast checker before launch.
- [ ] The page still works at 200% zoom and at 320px width with no sideways scrolling.
- [ ] Information is not given by color alone: the percentage and amounts are written as text next to the bar.

**Keyboard and screen readers**

- [ ] Every control reachable and usable with Tab, Shift+Tab, Enter and Space, with a visible focus outline.
- [ ] The amount buttons are announced as a group with a label ("בחרו סכום תרומה") and the selected amount is announced.
- [ ] The progress bar announces its value (the provided section does this with `role="progressbar"` and `aria-valuenow`).
- [ ] Animations respect "reduce motion" (the provided section does).
- [ ] Tested with NVDA (Windows) and VoiceOver (iPhone) by completing a full donation.

**Checkout and forms**

- [ ] Every field has a visible label; errors are described in text, not only in red.
- [ ] No time limit that cannot be extended; no CAPTCHA without an accessible alternative.
- [ ] The payment gateway's page is also accessible — ask the provider for its accessibility statement.

**Accessibility statement page (הצהרת נגישות)**

- [ ] Linked from the footer of every page.
- [ ] States the standard and level met, what was tested and when, known gaps and their workarounds.
- [ ] Names the accessibility coordinator with phone and email, and invites people to report problems.
- [ ] Updated date, reviewed at least once a year and after any redesign.

## Security checklist

The page never touches card numbers: donors pay on Shopify's checkout and the gateway, which carry the PCI DSS burden. Your job is to protect the admin accounts and the donor data you hold.

**Accounts**

- [ ] Two-step authentication (an authenticator app, not SMS where possible) for the owner and every staff account.
- [ ] The store owner account uses an organization email that two board members can recover.
- [ ] Each person has their own login with only the permissions they need; no shared passwords.
- [ ] Remove staff and collaborator access the day someone leaves; review the list every quarter.
- [ ] Approve collaborator (agency/freelancer) requests only for named people, and remove them when the work ends.

**Payments**

- [ ] Card details are entered only on Shopify checkout or the gateway's page — never in a custom form, email, WhatsApp or phone note.
- [ ] The gateway account has two-step login and payouts go to the amuta's bank account only.
- [ ] Turn on fraud alerts; watch for many small "card testing" donations and block them.

**Apps and code**

- [ ] Install only apps you need, from the Shopify App Store, with good reviews; check what customer data each app requests.
- [ ] Remove unused apps (their access to donor data ends when removed).
- [ ] Keep a duplicate of the theme before every code change; paste code only from trusted sources.
- [ ] Do not add third-party scripts (pixels, chat widgets) to the checkout without checking privacy impact.

**Donor data**

- [ ] Export donor lists only when needed, store them in the amuta's protected drive, never in personal email or WhatsApp.
- [ ] Decide a retention period (for example 7 years for receipts) and delete older personal data you no longer need.
- [ ] Keep a short written record of who can access donor data and how a breach would be reported.
- [ ] Know how to report a serious data breach to the Privacy Protection Authority.

## Go-live test checklist

Run these on the live domain with real payments the day before launch; refund the test donations afterwards.

- [ ] Donate ₪50 on a phone and on a desktop; the order appears in Shopify and the payout in the gateway.
- [ ] The donor receives an order confirmation and a valid donation receipt, with the amuta's name, number and the section 46 wording only if approval is valid.
- [ ] The receipt is reported to the Tax Authority the way your accountant set up.
- [ ] Refund one test donation; the receipt is cancelled or credited.
- [ ] Progress bar shows the right goal, amount, percentage and days left; update the amount and see it change.
- [ ] The marketing sign-up box is unticked by default, and a donor who leaves it unticked gets no newsletter.
- [ ] Footer links work: privacy policy, terms, refund policy, accessibility statement, contact.
- [ ] Accessibility checklist completed, including a full keyboard-only donation and a screen-reader donation.
- [ ] Page loads in under 3 seconds on mobile data (test with PageSpeed Insights).
- [ ] Shared link previews (WhatsApp, Facebook) show the right title, image and Hebrew text.
- [ ] Accountant and lawyer sign-off recorded with the date.

## After launch

The page needs a few recurring tasks to stay accurate and compliant.

| When | Task | Who |
| --- | --- | --- |
| Weekly during the campaign | Add new offline donations to "Offline / manual amount"; check the page total against the donation orders | Campaign manager |
| Every donation | Receipt issued and reported to the Tax Authority; cancellations reported too | Accountant / receipts system |
| Monthly | Reconcile Shopify orders, gateway payouts and receipts | Treasurer |
| Quarterly | Review staff and app access; report any foreign state-entity donations | Management |
| Campaign end | Post a thank-you update with the final amount; set the end-of-campaign message | Campaign manager |
| Annually | Review the accessibility statement and privacy policy; list donors of ₪20,000+ in the annual report; confirm s.46 and ניהול תקין are still valid | Management + accountant |
| After any site redesign | Re-run the Accessibility checklist and update the statement date | Web volunteer |

## Sources

These pages were found by web search but could not be opened directly from my environment, so the figures come from search summaries. Verify each one, especially amounts and dates, before launch.

- [Accessibility exemptions — Kol Zchut](https://www.kolzchut.org.il/he/פטור_מחובת_הנגשה_לאתרי_אינטרנט_ואפליקציות)
- [Accessibility exemption application — gov.il](https://www.gov.il/he/service/application_for_exemption_internet_people_with_disabilities)
- [Privacy notice duty — gov.il](https://www.gov.il/he/service/notice-obligation)
- [Privacy Protection Authority, July 2026 guidance (PDF)](https://www.gov.il/BlobFolder/news/news-15-07-26/he/media_06-07-26.pdf)
- [Anti-spam law compensation — Kol Zchut](<https://www.kolzchut.org.il/he/פיצוי_בגין_משלוח_דברי_פרסומת_ללא_הסכמה_של_הנמען_(חוק_הספאם)>)
- [Reporting donation receipts — gov.il](https://www.gov.il/he/service/report-public-institution-receipt-donation)
- [Section 46 tax credit — Kol Zchut](<https://www.kolzchut.org.il/he/זיכוי_ממס_הכנסה_בשל_תרומה_(סעיף_46)>)
- [Registrar of Amutot proper-management guidance 2018 (PDF)](https://www.gov.il/BlobFolder/policy/proper_management_guidelines/ar/association-2018.pdf)
- [Foreign state-entity donation reports — gov.il](https://www.gov.il/he/service/quarterly_report_about_foreign_entity_donation)
- [Shopify Payments supported countries](https://help.shopify.com/en/manual/payments/shopify-payments/supported-countries)
- [Shopify fundraising policy](https://help.shopify.com/cs/manual/compliance/legal/fundraising)
- [Shopify Acceptable Use Policy](https://shopify.com/legal/aup)
- [Distance-sale cancellation — Kol Zchut](https://www.kolzchut.org.il/he/ביטול_עסקת_מכר_מרחוק)

Shopify pages behind the automatic total, the direct link to payment, the product import and the optional typed amount (also read through search summaries):

- [Selling out-of-stock products — Shopify Help Center](https://help.shopify.com/en/manual/products/inventory/getting-started-with-inventory/selling-when-out-of-stock)
- [Create cart permalinks — Shopify developer docs](https://shopify.dev/docs/apps/build/checkout/create-cart-permalinks)
- [Using CSV files to import and export products — Shopify Help Center](https://help.shopify.com/en/manual/products/import-export/using-csv)
- [Add-to-cart limit — Shopify Help Center](https://help.shopify.com/en/manual/checkout-settings/add-to-cart-limit)
- [New add-to-cart limit — Shopify changelog](https://changelog.shopify.com/posts/new-add-to-cart-limit)
- [Cart Transform Function API (why a typed price needs Shopify Plus) — Shopify developer docs](https://shopify.dev/docs/api/functions/reference/cart-transform)
