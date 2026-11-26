# Strackr
Last verified: 2026-11-26 | Website: https://strackr.com | Category: publisher tool
## Summary
Strackr is a French-made ("Made in France", (c) 2018-2026) affiliate data aggregator for publishers: it pulls transactions, revenues, clicks and payments from 296 affiliate networks/direct programs into one dashboard, one REST API and an MCP server. Site meta-author is Julien Hany (founder per testimonials mentioning "Julien and his team"). It does not run affiliate programs or pay affiliates.
## Ideal customer / best fit
- Content creators/publishers, media brands, cashback apps, coupon/deal sites and comparison engines that work with many networks (customer page segments: Content Creators, Media Brands, Cashback App, Couponing). Named customers: Capital Koala, eDigitalPartners, Mucho Group, Joko (cashback), Le Site du Made in France, Ad-Click.
- NOT for brands/merchants wanting to launch or manage an affiliate program, or to track their own conversions.
## How it works
- You connect each network/program with credentials/API keys (connection data "encrypted and hashed"); Strackr polls network APIs, handles API changes/downtime and rate limits (e.g. "max 10 requests per minute"), normalises data and transaction status (pending/confirmed/declined).
- Adds metrics networks lack: Revshare (your commission %), CR, EPC; transaction detail incl. device, OS, referrer, landing page, click-to-order-confirmation time.
- Data refresh by plan: every 12h (Starter), every 6h (Professional, Enterprise), up to every 10 min (Custom).
- Sub-ID tracking supported (strackr.com/subid page).
## Features
- Tracking/data: transactions, revenues, clicks, payments, advertiser status, unlimited historical data, filters by network/advertiser/site.
- Segmentation: multi-site "Views" (2/5/5/unlimited), grouping advertisers, Categories.
- Publisher tools: Link Builder, Find programs (by keyword/URL), Deals (coupons/vouchers/promotions across networks; Custom plan only on pricing table).
- Inquiry Manager: file/recover untracked commissions, "from EUR 50/mo" add-on on all plans; also available via API.
- Reporting/alerts: daily email report, Slack (on-demand reports), mobile app, Google Analytics integration (Enterprise and Custom).
- Admin: users 1/2/5/unlimited, Two-Factor Authentication, support Chat/Email (Phone on Custom), live demo at app.strackr.com/?demo.
## Integrations
- Networks (296; 2,357,000+ programs claimed): Awin, CJ Affiliate, Rakuten Advertising, Impact.com, TradeTracker, Partnerize, TradeDoubler, Effinity, Daisycon, Kwanko, Adtraction, Webgains, TimeOne, Affilae, FlexOffers, Amazon (import file), eBay Partner Network, Partner-ads, digidip, Ascend by Partnerize, Admitad, Booking.com, Sovrn Commerce, Skimlinks, Commission Factory, PartnerStack, AvantLink, Target Circle, AffiliatePort, addrevenue.io, Google AdSense, financeAds, Propelbon, Brandreward, Bol.com, AdCell, PartnerBoost, LinkConnector, Casaneo, Linkbux, Yieldkit, 2Performant, AliExpress, The Affiliate Gateway, Paid On Results, AffiliateFuture, Refersion, INIS.pl, retailAds, CityAds, Adpump, Gambling Affiliation, Optimise, Kelkoo, MyLead, LinkHaitao, Soicos, Indoleads, GetYourGuide, Stripe, Wildlink, Ecomnia/Gekko, Cactus Media, AdsByMoney, Takeads, Katalys, Mediaffiliation, Stay22, ClickBank, Oponia, webePartners, Oui.SNCF, MCANISM, SourceKnowledge, Loyalize, Kindred, Avelon Network, PubAdHub, Cartlinks, Veoxa, Bixgrow, Noctemque, Wink, Bemove, Pickalink, BlueAff, Levanta, Monabanq, mrge, Sale Gains, Belsimpel.nl, R-Advertising, Travelpayouts, Hotel Planner, Thomann, Eficads, Dognet, Kayak, ClickDealer, Salus Group, Boostiny, Plebicom, Infomaniak, eHUB, communicationAds, Shopnomix, Gdeslon, Clickwise, Mollie, Moxielinks, Drillisch Online, Paylode, Bluehost, A4G, Doaff.net, Manifesto, Profitshare.bg/.ro, Teachable, FinanceQuality, Alibaba, Smart4ads, HealthTrader, IT Media, Vitrado, Leads.su, MoreNiche, AFC Home Club, vCommission, plus many more (full list at strackr.com/networks).
- SaaS affiliate platforms whose hosted programs are reachable: Affise, Cake, Daisycon, Easy Marketing, Effinity, Everflow, GRIN, Goaffpro, HitPath, Ingenious Technologies, LeadsPedia, MyAp, Partnerize, Post Affiliate Pro, Qualityclick, Scaleo, Trackier, Tracknow, Tradedoubler, Tune, lead alliance, verticalAds.
- Tools: Google Analytics, Slack, email, iOS/Android mobile app (strackr.com/mobile), Claude/ChatGPT/Claude Code/Codex CLI via MCP. Missing networks added "at no charge" on request.
## Tech stack & developer support
- SaaS web app. Unified REST API (Custom plan "Affiliate API" module; also gives Link Builder and program-search tools via API; exposes source network IDs for migration).
- MCP server https://mcp.strackr.com/mcp: read-only by design; OAuth sign-in (respects 2FA) or Admin-created bearer token; listed in Claude's connector directory; tested with Claude.ai, ChatGPT, Claude Code. Link builder is the only non-read tool and changes nothing at the network. Included with Affiliate API module.
- Security: credentials encrypted/hashed, 2FA; no SOC 2/ISO claim found.
## Countries, currencies, languages & payouts
- Pays no one. UI languages: English and French. Billing currency EUR. Payment: credit cards (Visa, MasterCard, American Express). Countries restrictions: not found.
## Marketplace / network
- No (aggregator only; Deals page is coupon discovery).
## Pricing
- 30-day free trial, no card; plans changeable any time; "5 minutes installation".
- Starter EUR 10/mo: 1,000 transactions, 10 networks, 12h refresh, 2 views, 1 user.
- Professional EUR 25/mo: 3,000 tx, 20 networks, 6h refresh, 5 views, 2 users.
- Enterprise EUR 50/mo: 6,000 tx, 30 networks, 6h refresh, 5 views, 5 users, Google Analytics.
- Custom (quote; simulator in account): unlimited tx/networks/users/views, 10-min refresh, API, MCP, Deals, phone support.
- Inquiry Manager from EUR 50/mo on any plan. Per pricing table, Starter/Pro lack Google Analytics; Slack, mobile, email on all.
## Reviews
- Capterra: no listing found. G2: profile exists, 0 reviews (seed, checked 2026-11-26). No rating/ranking available. Vendor testimonials only (Capital Koala, Joko).
## Strengths
- Very cheap entry; broadest network coverage in the category (296); unified API ideal for cashback/comparison apps; MCP for AI assistants; free trial without card.
## Weaknesses / watch-outs
- No independent reviews; transaction caps on low plans; API/MCP/Deals only on Custom; 6-12h refresh on cheap plans; EN/FR only.
## Sources
https://strackr.com ; https://strackr.com/pricing ; https://strackr.com/networks ; https://strackr.com/affiliate-api ; https://strackr.com/mcp
