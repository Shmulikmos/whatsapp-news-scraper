# Easify fields on the donation pages

How the [Easify Product Options](https://apps.shopify.com/easify-product-options) app fits the
two sections here: `crowdfunding-campaign` (the campaign page) and `donation-page` (the standalone
donation page). Both take app blocks the same way.

The facts about Easify below come from its own documentation and App Store listing, read on
29 November 2026. The section's side was tested with a stand-in field. **The real app has not
been tested on these pages yet**: see [Test before launch](#test-before-launch).

## What Easify offers

| | |
| --- | --- |
| Field types | Text box, text area, number, dropdown, radio buttons, checkbox, buttons, switch, date picker, time picker, date range, file upload, color and image swatches, quantity, dimension, range slider, and layout pieces (heading, paragraph, divider, custom HTML). |
| Settings per field | Label, required, placeholder, help text, tooltip, minimum and maximum length or value, width. |
| Conditional logic | Show a field only when another Easify field has a certain value (all plans), or only when a certain product variant, here a certain amount, is chosen (Pro). |
| Where the answers go | Onto the order, as properties of the donation item. Shopify admin lists them under the item. Order emails and packing slips show them only after you add Easify's snippet to the template. |
| Free plan | 15 field types (the listing does not say which), unlimited option sets, logic between Easify fields. |
| Pro, $9.99/month | 28 field types, price add-ons, logic based on Shopify variants, multi-file upload, in-cart editing. 14-day trial. |
| Premium, $19.99/month | Adds order tags and order notes, remembered choices, live preview. |

Fields that suit a donation page: dedication name (text box), "in honor of" or "in memory of"
(radio buttons), a message (text area), anonymous gift (checkbox or switch), fund or designation
(dropdown), who to notify (text box).

## Keep the amount off Easify

Use Easify for information fields only. The amount stays on the donation product's own amounts
(its variants), which gives one item at its real price on the payment page and the receipt.

- Easify has no field where the donor types a price. The nearest are Quantity with a price per
  unit, and a formula on Dimension. Both need a paid plan.
- Any price set on an Easify field is an extra charge on top of the product's price. The
  payment page lists it as a separate entry below the product, not as the donation itself.
- By default an add-on price is multiplied by the quantity of the main product.
- Add-on prices do not work with discount codes.

## Setup

1. In Easify, create an option set with your fields and assign it to the donation product
   (the campaign product, the general donation product, or both).
2. **Online Store → Themes → Customize → App embeds**: switch on **Easify Product Options** and
   click **Save**. Easify stays inactive until this is saved, and it has to be done again on
   every new theme.
3. Open the page's template. In the **Crowdfunding campaign** section choose
   **Add block → Apps → Easify Product Options**, then **Save**. The option set shows only when
   both the app embed and the app block are active.
4. To show the fields in the donor's email, add the snippet from Easify's guide
   [Show Custom Options On Order Confirmation Emails](https://easifyapps.com/docs/show-custom-options-on-order-confirmation-emails/)
   under **Settings → Notifications → Customer notifications → Order confirmation → Edit code**.
   There is a matching guide for the staff email and for packing slips.

## What the section does for app fields

- An app block is placed inside the donation form, between the amounts and the donate button.
- While an app block is in the section, **After clicking donate → Automatic** adds the donation
  to the cart and sends the donor straight on to payment, instead of opening the payment page
  directly. Everything inside the form is posted with the donation.
- Tested in a simulated store with a stand-in text field: the typed value arrives with the
  donation as a property of the item, at quantity 1 and the chosen amount. An earlier unpaid
  donation of the same product left in the cart is removed first.
- In `donation-page/` (both languages) and in `english-us/`, the donate button carries the
  standard name `add`, and the hidden variant field fires a `change` event when the donor picks
  another amount. Shopify themes do both, so that apps can find the button and follow the
  chosen variant. Easify's guides for page builders say its options do not load on a page that
  has no Add to Cart button. These two changes are not in the crowdfunding sections in
  `english/` and `hebrew/` yet.

## Test before launch

Easify's own post-setup checklist, applied to a donation. Use the live page and a real
donation of the smallest amount, then refund it with Restock ticked.

1. The fields show on the page, on a computer and on a phone.
2. A required field left empty stops the donation.
3. The payment page shows one item, quantity 1, at the chosen amount.
4. The order in Shopify admin lists the field values under the item.
5. The donor's email shows them (after the snippet in step 4 of Setup).

## If something fails

| What you see | What to check |
| --- | --- |
| Fields do not show | App embed switched on **and saved**; option set assigned to this product; app block added in this template's section. |
| Fields show, but the order has none | Section setting **After clicking donate** is on Automatic (or "Add to cart, then payment"). Another app that changes the cart can also drop them. |
| Still failing | Write to Easify's live chat. Tell them the page is a custom theme section with a standard product form (`action="/cart/add"`), a submit button named `add`, and their app block inside that form. |

## Sources

- [App Store listing](https://apps.shopify.com/easify-product-options)
- [Activate the App on your Theme](https://easifyapps.com/docs/app-activation/)
- [Reposition Your Option Set with the App Block](https://easifyapps.com/docs/add-the-app-block/)
- [Must-read: Post-Setup Checklist for Options](https://easifyapps.com/docs/must-read-post-setup-checklist-for-options/)
- [Set up Add-on Price](https://easifyapps.com/docs/set-up-add-on-price/)
- [General Settings](https://easifyapps.com/docs/general-settings/)
- [Easify Product Options x PageFly](https://easifyapps.com/docs/easify-product-options-x-pagefly-landing-page-builder/)
- [Show Custom Options On Packing Slips](https://easifyapps.com/docs/show-custom-options-on-packing-slips/)
- [Shopify: cart permalinks](https://shopify.dev/docs/apps/build/checkout/create-cart-permalinks)
