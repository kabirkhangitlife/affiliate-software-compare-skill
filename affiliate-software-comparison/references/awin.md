# Awin
Last verified: 2026-11-26 | Website: https://www.awin.com | Category: network

## Summary
Awin is a global affiliate/partnership network and platform (Awin Group, HQ Berlin per Awin compliance page; Awin Inc. in the US). It acquired ShareASale in 2017 and finished migrating all active ShareASale customers to Awin in Aug 2025 (see shareasale.md). Awin states 9,500+ advertisers and 250,000 active publishers (US/ShareASale combined, Aug 2025) and 1M+ partners in its directory; creator pricing page cites 30,000+ brands.

## Ideal customer / best fit
- Advertisers: starters and SMBs (Access plan, self-managed, no long contract), growing teams (Accelerate), enterprises and agencies (Advanced). Retail, travel, finance, telco etc. Strong in EU/UK, now US, BR, MX.
- Publishers: free to join (small refundable deposit); content creators/influencers (Instagram-connect signup), media/editorial, coupon, cashback, loyalty, comparison, tech partners, subnetworks.
- Not ideal: advertisers wanting zero per-transaction fee (tracking fee always applies); SaaS recurring-revenue programs (no recurring/subscription focus found); anyone needing opaque-free fast support (see reviews).

## How it works
- Advertiser sets partner commission (% of sale or CPL fixed); pays Awin monthly plan fee plus a tracking fee per transaction; Awin tracks, advertiser validates (or auto-validates), Awin collects and pays publishers twice monthly (balance must hit threshold by 15th or last day of month).
- Tracking: hybrid = MasterTag on all pages + client-side conversion tag + fallback image pixel + server-to-server (S2S) + Shopify web pixel; cookies awXXXXX, _aw_m_XXXXX, _aw_sn_XXXXX (XXXXX = advertiser ID). Last-click dedup via `source` query parameter (channel parameter). Cookie window/attribution rules: Awin help has "cookie types and attribution hierarchy" page; exact default window not read.
- Payouts are made from Awin to publishers from advertiser funds (managed payments on Accelerate/Advanced).

## Features
- Tracking & attribution: MasterTag, conversion tag, fallback pixel, S2S/Conversion API, product-level tracking (PLT), deduplication, customer acquisition (new vs returning) parameter, custom parameters (p6), consent signals framework, cross-border, post-view, app tracking, offline, voucher attribution, Conversion Protection Initiative, Attribution Manager (Advanced).
- Commissions: commission groups (Access: up to 3 groups by product ID, category, new/existing customer; Accelerate: unlimited by product ID, category, SKU, new/existing, coupon code, clicks on website, campaign, publisher, sub-partner ID, transaction date; Advanced adds attribution and custom rules), commission sharing, Bonus Manager, Commission by Basket Value, CPC campaigns, CPL model.
- Portal & recruitment: 1M+ partner directory, personalised partner recommendations, Opportunity Marketplace, Communication Center, automated partner emails, Visibility Planner, link builder/QR codes, creatives, offers/coupons, product feeds, migrate-partners tool, Awin Index score, Ava AI assistant, AI visibility report. Branded private network (Accelerate+).
- Payouts: managed partner payments (Accelerate/Advanced), invoicing/Direct Debit, prepayment accounts (API).
- Fraud/compliance: manual publisher application vetting with card-based deposit, compliance partner checks, fraud-prevention measures, account restrictions, two-step verification.
- Reporting: transactions, performance over time, publisher/product/device/creative/commission-group reports, journey path, funnel, publisher crossover/incrementality, sector and competitor benchmarking (Accelerate+), custom reports (Accelerate+/Advanced), Tableau/Power BI mentioned by Capterra (third-party).
- Admin: unlimited team members on all plans, user permission types.

## Integrations
- Ecommerce (official docs): Shopify (app v5.6.0), WooCommerce, Magento/Adobe Commerce (2.3-2.4.8), BigCommerce, PrestaShop, OpenCart, Lightspeed, Salesforce Commerce Cloud, Shoplazza, Shopware 5 and 6, Squarespace, Wix.
- Tag managers: Google Tag Manager (client and server-side), Adobe.
- App tracking: Adjust, AppsFlyer, Branch, Button, Kochava, Singular.
- Automation: Zapier (listed by Awin API docs); Awin MCP (official docs). Analytics: Google Analytics 4 guidance. Recurring billing caveats: Recharge and Chargebee need manual/GTM setup.
- Other: LTK, Skimlinks sub-partners (commission rates), technology partners via MasterTag plugins.

## Tech stack & developer support
- Hosting: SaaS. REST APIs (advertiser, publisher, user): partnerships, tracking links, transactions, payments, billing/prepayment, performance reports, link builder, product feeds (Google format), offers, Conversion API, transaction notifications (webhook-style); bearer-token auth. Advertiser APIs only on Accelerate and Advanced. Awin MCP server (docs: overview, access, tools, security, limits). Developer docs at help.awin.com/developers. No SDKs per se; JS tags + S2S.
- Compliance: GDPR page, information-security page; SOC 2/ISO certification not verified.

## Countries, currencies, languages & payouts
- Advertiser plans/pricing pages exist for territories: US, UK, DE, ES, FR, IT, NL, PL, BR, MX (US pricing page list); the site territory switcher also lists AU, BE, CA, IE, AT, PT, CH, Nordics. 
- Publisher payouts: SEPA, BACS, ACH, domestic payments in NOK, SEK, DKK, PLN, CHF; international wire via Payoneer (pay in a currency different from bank country).
- Minimum thresholds: GBP 20 / EUR 20 / USD 20 (others USD-equivalent); default if unset: 50 GBP/EUR/USD/CHF/AUD/BRL, 100 CAD/PLN, 500 SEK/NOK. Payments twice monthly. Tax profile API exists; tax-form detail not read.
- Joining fee: publisher sign-up deposit (UK page: GBP 5; another Awin help page: 1 EUR/GBP/USD) credited to the account and reimbursed at first payment threshold; invitation codes from advertisers waive it. Seed data's "about 1" figure is partly right; amount varies by page.
- UI languages: not verified (territory sites in several languages).

## Marketplace / network
Yes. Awin network; Opportunity Marketplace; 9,500+ advertisers / 250K active publishers (Aug 2025 post-ShareASale).

## Pricing
- Access: $49/mo + 3.5% tracking fee per transaction; first month free; 3-month minimum with 14-day cancellation notice; self-managed.
- Accelerate: from $99/mo + 2.5% tracking fee; APIs, custom reports, managed payments, benchmarking, private network.
- Advanced: custom pricing; all features, unlimited commission rules, competitor benchmarks, flexible invoicing.
- Alternative rates for programs without transaction values (finance/telecom). Publisher commission is paid on top of the tracking fee. Publishers/creators: free (deposit). Service packages (managed) priced separately: not found. (awin.com/us/pricing/advertisers, 2026-11-26)

## Reviews
- Capterra: 3.9/5 (24 reviews, 79% positive sentiment on one page; other regional pages show 19 reviews, ease of use 4.1, customer service 3.5; Canada page 4.1 from 15). Pros: large publisher base, ease of use, reporting/commission structure. Cons: support/cancellation, forced ShareASale migration, setup. No ranking badge seen.
- G2: 4.1/5 with 459 reviews (Awin page, search snapshot); a G2 comparison page (Nov 2026) shows 4.2/5 (694-695) - counts differ by page. Top pros: ease of use (194), affiliate marketing; cons: poor customer support (55), not intuitive, improvement needed. Awin claims G2 badges: Best Marketing and Digital Advertising Software 2026, Summer 2026 Leader, Most Implementable Mid-Market, Top 50 Best Software 2025 (vendor-reported).

## Strengths
- Huge cross-border publisher base; fair low-cost entry (Access); rich commission rules; hybrid S2S tracking; broad ecommerce plugins; APIs and MCP; free for publishers.

## Weaknesses / watch-outs
- Tracking fee on top of subscription; APIs/reports gated to Accelerate+; support and cancellation complaints, post-migration billing issues; coupon-heavy publisher mix; Shopify Checkout Extensibility and script-tag deprecation (1 Mar 2027) require app update.

## Sources
https://www.awin.com/us/pricing/advertisers ; https://www.awin.com/us/pricing/content-creators ; https://www.awin.com/us/news-and-events/awin-news/awin-shareasale-new-era ; https://success.awin.com/articles/en_US/Knowledge/What-are-the-payment-thresholds ; https://www.awin.com/gb/compliance-and-regulations/application-process-and-joining-fee ; https://help.awin.com/llms.txt ; https://help.awin.com/developers/docs/shopify ; https://www.g2.com/products/awin-com ; https://www.capterra.com/p/201673/Awin/ ; WebSearch results (third-party/aggregated, 2026-11-26)
