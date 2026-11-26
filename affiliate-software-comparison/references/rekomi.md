# Rekomi
Last verified: 2026-11-26 | Website: https://rekomi.com | Category: program software (payer-of-record payouts) + planned creator network

## Summary
Rekomi is affiliate and referral software for SaaS and ecommerce that also pays affiliates worldwide, collects W-9/W-8 forms and files US 1099-NECs as payer of record. Owned by Uplup Inc. (Miami, FL, USA); a young vendor (Capterra reviews begin mid-2026). Verified Stripe Partner and listed on the Stripe App Marketplace.

## Ideal customer / best fit
- Small to mid SaaS, ecommerce, AI tools, course creators, agencies (multi-brand workspace); bootstrappers to Series A/B. Especially brands on Paddle/Lemon Squeezy/Polar etc. outside Stripe countries (Capterra reviewer cites Paddle support). Business can be in virtually any country (sanctioned excepted).
- Not for: buyers wanting a mature long track record, SAML SSO (roadmap), sub-ID tagging (roadmap), a live marketplace (network is "soon").

## How it works
- Tracking: first-party cookies (custom domain beats ad blockers), signed server-to-server hooks, per-affiliate coupon codes (credit without click), browser pixel for no-code platforms, refund clawback endpoint. Webhooks HMAC-SHA256 verified with 300s replay window.
- Cookie window: max 60 days on Starter; custom on Growth/Pro. Refund hold Instant-90 days (default 30).
- Commissions: per sale (flat/percentage), recurring (one-time, capped, lifetime), CPC, CPL (invite-only, budget cap, fraud-scored), lead bounty on sale campaigns, tiered, delays/caps/stickiness, per-affiliate rates and partner groups, per-product rates, churn-aware reversal, refund mirror.
- Payout flow: affiliates onboard via Stripe Connect Express (or PayPal/bank-deposit rails); brand clicks Run payout; brand funded via bank transfer or auto-debit (US/EU/UK/Canada bank). Payouts settle in USD.

## Features
- Tracking: link, coupon, product and page deep links (up to 20 per campaign), S2S API, pixel, migration slug preservation (recognizes params of 23 platforms incl. Rewardful, FirstPromoter, Tolt, Reditus, Awin, ShareASale, CJ).
- Affiliate portal: free yourbrand.rekomi.com portal; custom domain (all plans); white-label on own domain (Pro); landing page builder (16 theme presets); embed widget (Growth+); creative asset library; affiliate side in 19 languages; 2-tier sub-affiliate recruiting (hard-capped, not MLM).
- AI: AI co-pilot (Claude-based) ranks Stripe customers likely to refer and drafts outreach (Growth+); hosted MCP server with 56 tools (all plans) and install assistant.
- Fraud: real-time IP/proxy/VPN/Tor/datacenter/bot scoring for CPC/CPL; per-IP and per-affiliate caps; link scanning; review queue.
- Reporting: five reports, referred-customer list, top products; multi-currency reporting (Pro). Broadcast emails 1,000/10,000/50,000 per month by plan.
- Admin: team seats 2/5/unlimited; append-only audit log; Postgres row-level security; TLS 1.3; DPA (custom DPA on Enterprise).

## Integrations
- Billing/ecommerce (native): Stripe (OAuth+Connect or Marketplace app), Paddle Billing, Braintree, Shopify app, WooCommerce (WordPress plugin), Wix, BigCommerce, Lemon Squeezy, Chargebee, Polar, Recurly, Gumroad, Creem, Dodo Payments, Mollie; any other gateway via S2S API.
- Pixel-compatible: Memberstack, Outseta, Podia, Teachable, Thinkific, Ghost, Beehiiv, Kit, Webflow, Framer, Bubble, MailerLite, Ontraport, GoHighLevel (platform connections credit sales on beehiiv/Kit/MailerLite/Ontraport/GHL).
- CRM/email (39 listed): Mailchimp, Klaviyo, Omnisend, Brevo, GetResponse, GoHighLevel, ConvertKit (Kit), ActiveCampaign, Beehiiv, Ontraport, MailerLite, Moosend, Drip, SendGrid, Mailjet, EmailOctopus, Flodesk, Iterable, Campaign Monitor, Pabbly, Emma, Maropost, Customer.io, Freshsales, Listrak, Sendlane, SendFox, Benchmark, Campaigner, Cordial, E-goi, iContact, Sailthru, Selligent, Sendy, Vero, Vision6, Braze, Ortto. Capterra also lists Freshdesk.
- Automation: Zapier (9 triggers, 9 actions, 4 searches). Importers from 22 platforms (API: Rewardful, Affonso, FirstPromoter, Tolt, Lemon Squeezy, impact.com, Everflow; CSV: Tapfiliate, PartnerStack, Dub Partners, Gumroad; custom CSV).

## Tech stack & developer support
- SaaS. Public REST API (read+write), customer webhooks, S2S tracking API, JS/pixel, hosted MCP (Claude, Cursor, ChatGPT), Zapier. SDK languages: not found. Security: GDPR-ready DPA, sub-processor list, status.rekomi.com; SOC 2/ISO: not found.

## Countries, currencies, languages & payouts
- Payouts to affiliates in 130+ countries: Stripe Express bank (41 countries), bank deposit (60 more), PayPal (31 more). Sales recorded in 135+ currencies; payouts settle in USD (mid-market rate shown). UI: affiliate side 19 languages; brand UI English.
- Brand fee: flat 3% of payouts, all-in. Affiliate cost passed through: Stripe $2.25/month + 0.25%; bank deposit $1.50 + 0.75-2.25%; PayPal 2% capped $20. W-9/W-8 collected; 1099-NEC filed (US). Sanctioned countries excluded.

## Marketplace / network
- Planned ("soon"): curated creator network; creators get public pages, escrow brand deals, $0 creator fees. Currently invite-only private programs.

## Pricing
- Starter $29/mo ($24 annual, $290/yr): 1 campaign, 2 seats, $2.5K/mo payout guide. Growth $49 ($41, $490/yr): unlimited campaigns, 5 seats, AI co-pilot, $15K guide. Pro $99 ($83, $990/yr): unlimited seats/payouts, white-label, sending domain, multi-currency reporting, Slack support. Enterprise custom (contract, BYO DPA, security review).
- 3% payout fee on all plans/Enterprise. 14-day trial (card via Stripe, cancel free). Unlimited affiliates; price grandfathering; Shopify/Wix/BigCommerce app stores bill via platform.

## Reviews
- Capterra: 5.0 (7 reviews, all 5 stars). Pros: built-in payouts and tax, Paddle support, simple, support. Cons: new, no mobile app, advanced settings take time. Some reviews are founder/blogger-written; vendor replies visible.
- G2: 4.9 (11 reviews, Nov 2026). No rankings/badges found.

## Strengths
- Payouts, tax forms and 1099 included; broadest billing coverage (Paddle, Polar, Mollie etc.); cheap entry; MCP/AI; link-preserving migration.

## Weaknesses / watch-outs
- Young vendor, tiny review base; 3% payout fee on top; payouts USD only; network not live; no sub-ID yet; 60-day cookie cap on Starter; limited certifications.

## Sources
https://rekomi.com ; https://rekomi.com/pricing ; https://rekomi.com/fees/payouts ; https://www.capterra.com/p/10044866/Rekomi/ ; https://www.g2.com/products/rekomi/reviews
