# Order page prototype

A clickable prototype of the order page in the customer account, built to test how customers manage their subscription and change their payment method.

## Open it

Open `index.html` in any browser. No install or build step needed.

To share it as a link, turn on GitHub Pages for this repository (Settings → Pages → Deploy from branch → `main`, folder `/root`).

## What you can click

- **Change payment method:** keep the current card, add a new card, or switch to invoice.
- **Cancel subscription:** confirm, and the page switches to the cancelled state.
- **Reactivate subscription:** brings a cancelled subscription back.
- **Renewal options, Upgrade, License statement, Contact sales:** placeholder modals.

## Prototype settings

The dashed strip below the card is not part of the design. Use it to switch between:

- **Status:** Active, Cancelled (paid period left), or Ended
- **Plan:** annual or subscription with lifetime
- **Reset prototype:** back to the starting state

Remove the `proto-bar` block in `index.html` if testers shouldn't see it.

## Notes

- Product names (Product X, Product Y), prices and dates are example data.
- Fonts load from Google Fonts. Without internet, the page falls back to the system font.
