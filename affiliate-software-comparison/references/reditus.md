# Reditus
Last verified: 2026-11-26 | Website: https://getreditus.com | Category: program software + B2B SaaS affiliate network/marketplace (+ in-app referral)

## Summary
Reditus is affiliate-management and in-app referral software built exclusively for B2B SaaS with subscription billing. It pairs program tooling with a 28,000+ B2B SaaS affiliate network, a marketplace and an AI "Affiliate Finder" for recruitment. Operated by Reditus B.V., Kapelweg 12, 3951 AC Maarn, Netherlands; founded 2020 by Joran Hofman (a former Head of Customer Success, per G2 profile).

## Ideal customer / best fit
- B2B SaaS with recurring revenue, often PLG; pricing tiers are capped by ARR generated through affiliates/referrals (combined: $60K / $360K / unlimited).
- Teams with no affiliates yet who want recruitment help (network + Affiliate Finder), or teams migrating from Rewardful/other tools (free white-glove migration; claims Insightful tripled affiliate revenue after leaving Rewardful).
- NOT for ecommerce/consumer: vendor states "if you're consumer or ecommerce, we're probably not the right fit". Capterra reviewer: not ideal for deep customization, complex multi-tier structures, or Shopify/physical-product tracking.

## How it works
- Tracking: JS tracking script in the header of the main domain and every funnel subdomain (GTM works) + signup snippet `gr('track','conversion',{email})` fired once on successful signup (or your own unique ID). "Privacy-friendly UID tracking (no emails needed)"; Stripe coupon tracking. Vendor says cookie typically needs no consent (based on a Dutch lawyer's opinion; may not hold e.g. in Germany); a consent banner blocking the script means declined visitors are not credited.
- Defaults for new programs: 60-day cookie window, $100 payout threshold (both editable). Migration keeps a 30-day cookie transition window.
- Revenue: Stripe connected natively; any other processor (Paddle, Chargebee, Lemon Squeezy, PayPal...) via Payments API.
- Payout flow: each month one overview of commissions; brand pays it by card (+5% fee) or invoice (+2% fee); Reditus pays each affiliate by PayPal, Wise or bank transfer. Affiliates pay nothing.
- Demo bookings tracked via Calendly or HubSpot calendar integration.

## Features
- Tracking & attribution: UID tracking, Stripe coupon tracking, fraud detection with auto-reject, API + webhooks.
- Commissions & rewards: recurring commissions; multiple affiliate tiers (public tiers auto-promote by paid referrals; private invite-only tiers); campaigns (public campaigns on Scale Up+); in-app referral program with unlimited advocates and double-sided benefits.
- Affiliate portal & recruitment: signup/landing pages generated from company details; onboarding emails; resources; Affiliate Finder (enter domain, finds competitors/keywords, AI-scores affiliate matches); vetted affiliate database (Scale Up+: specialty, audience size, past performance); marketplace listing (annual Scale Up/Enterprise).
- Payouts & tax: automated payouts included on all plans (see fees). Tax form handling: not found.
- Reporting: per affiliate clicks/referrals/revenue/commission; day/week/month by program, affiliate or tier.
- Admin/team: unlimited affiliates and users; email+chat support; Dedicated AM, Slack Connect, roadmap access (Scale Up+); named CSM, SLA, MSA/DPA (Enterprise).
- Services: free migration (all plans); Launch package $2,500 one-time (6-week guided launch, 25+ affiliates; Scale Up/Enterprise); Done-for-you from $2,750/mo (6-month minimum); Featured marketplace listing $150/mo.

## Integrations
- Payment: Stripe (native), Paddle, Chargebee, any processor via Payments API (Lemon Squeezy, PayPal named in help).
- CRM: HubSpot. Email/messaging: User.com. Calendar: Calendly, HubSpot calendar. Notifications: Slack.
- Automation: Make and Zapier have no native app; they work via Reditus webhooks/API. Website builder: Bubble guide exists.
- Capterra lists only Calendly, HubSpot CRM, Paddle, Slack, Stripe. Integration page shows 6 items (HubSpot, Make, Zapier, Slack, Stripe, User.com).

## Tech stack & developer support
- SaaS only. First-party JS tracking script + conversion snippet; Stripe native; Payments API + Reditus API + webhooks. SDKs/MCP: not found. Security: Trust Center at trust.getreditus.com (certifications not verified); GDPR (EU company); DPA/MSA on Enterprise.

## Countries, currencies, languages & payouts
- Payouts: PayPal, Wise, bank transfer; reviewers say more methods/crypto and clearer payout timing would help (Capterra, third-party).
- Fee: 5% (card) / 2% (invoice) on commissions paid. Supported countries, currencies, tax forms/VAT: not found. G2 lists languages English and Dutch.

## Marketplace / network
- Yes: Reditus Marketplace (app.getreditus.com/marketplace), 28,000+ B2B SaaS affiliates, "$11M+ generated", 200+ SaaS customers. Listing needs annual Scale Up or Enterprise plus completed install. Affiliates join free; Reditus is paid by SaaS companies.

## Pricing
- Growth $99/mo annual ($1,188/yr; list $149/mo monthly), up to $60K ARR; 14-day free trial (no card). Scale Up $399/mo ($4,788/yr, 12-month annual-only), up to $360K ARR. Enterprise from $799/mo ($9,588/yr, annual-only), unlimited ARR, custom contracts.
- Free plan removed (replaced by trial). Capterra still shows old Free/Startup $59/Starter $99/Growth $199 (stale).
- Payout fee 5% card / 2% invoice on top of commissions. Monthly Growth cancel anytime; annual = 12-month term.

## Reviews
- Capterra: 4.7 (28 ratings shown; 27 reviews in summary) - ease 4.8, value 4.6, support 4.7, features 4.5. Pros: easy dashboard, marketplace for discovery, responsive support, cheaper than PartnerStack. Cons: payout options/timing, wants more marketplace programs and richer reports, limited customization. Many reviews are by affiliates. No badge found.
- G2: 4.7 (80 reviews, Nov 2026; earlier seed 4.8/65). Praise UI and support; complaints: limited payout options, manual payouts. Trustpilot 4.5/17 (third-party).

## Strengths
- Only B2B-SaaS-specific network in this batch; recruitment tools; payouts handled; free migration with preserved links.

## Weaknesses / watch-outs
- ARR caps push upgrades; marketplace needs annual commitment; payout fee on top; no ecommerce; thin integration list; reviews skew affiliates.

## Sources
https://getreditus.com ; https://getreditus.com/pricing ; https://getreditus.com/integrations ; https://getreditus.com/help/full-installation-guide ; https://www.capterra.com/p/233354/Reditus/ ; https://www.g2.com/products/reditus/reviews
