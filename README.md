# Frozen Payouts Help

Static guide site for sellers whose Stripe, PayPal or Shopify Payments payouts are frozen or held. Hosted on GitHub Pages.

Pages:
- index.html
- stripe-paused-my-payouts.html
- stripe-reserve-on-my-account.html
- paypal-account-limited-funds-held.html
- paypal-180-day-hold.html
- shopify-payments-account-on-hold.html

The free checklist links use the placeholder `FREEBIE_URL`. After the free checklist is published on Gumroad, replace it:
```
grep -rl FREEBIE_URL . | xargs sed -i 's#FREEBIE_URL#<freebie gumroad url>#g'
```

Analytics: GoatCounter, same account as the Agent Toolkit site (agenttoolkit.goatcounter.com). Pages here are recorded under the /frozen-payouts-help/ path.
