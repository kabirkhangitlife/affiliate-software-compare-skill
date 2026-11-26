# Keitaro
Last verified: 2026-11-26 | Website: https://keitaro.io | Category: tracker (self-hosted ad/affiliate tracker)
## Summary
Keitaro is a self-hosted traffic tracker you install on your own server under a license (company: Apliteni, per site link). It routes clicks via campaigns and flows, tracks conversions via S2S postbacks, hosts landing pages and offers, and provides click/admin APIs. No SaaS/cloud version per site FAQ heading (answer text not captured).
## Ideal customer / best fit
- Media buyers, CPA/affiliate teams, agencies comfortable running a VPS/VDS; cost-sensitive high-volume traffic.
- NOT for: teams wanting turnkey cloud tracking, brands running partner programs/payouts.
## How it works
- Install via script on a clean CentOS 9/10 Stream KVM server (no control panel), 20GB SSD+, 4GB RAM recommended minimum (2GB possible with performance issues); no NAT. Sizing: <100K clicks/day 4GB/2CPU VPS up to 5-10M clicks/day 64GB/8CPU VDS.
- Campaigns > flows (streams) with filters, landing pages (local/redirect/preload/action), offers, multioffers; tracking via redirect, tracking script, KClient PHP/JS, WordPress plugin, banners. Conversions by S2S postback; affiliate-network and traffic-source templates; conversion import; FB/TikTok pixel and conversions.
## Features
- Tracking: per-minute data, click API, S2S postbacks and placeholders, JS adapter, IPv6, built-in GEO DB, bot lists, flow monitoring, traffic simulation, conversion cap, split testing of LPs/offers.
- Landing pages: local hosting and built-in editor.
- Reporting: dashboard, trends, custom reports, click log, conversion-date reports, custom metrics, ClickHouse backend, drill-downs, global search.
- Admin: users and permissions (1/1/up to 5 on individual plans), Admin API keys, user scripts, Keitaro CLI, custom redirect/action/filter/placeholder (PHP interfaces), privacy settings, MCP settings page, security hardening, admin dashboard protection.
- Costs: manual update plus Facebook/Google Ads/TikTok cost integrations.
## Integrations
- Third-party integrations (docs): Facebook Conversions, Facebook Costs, Google Ads, TikTok, Dolphin, FBTool, Cloudflare, Namecheap; HasOffers traffic-source template. Pricing page: Facebook, 5 Google Ads, 5 TikTok, Cloudflare, Namecheap. Partner-published postback guides exist (ExoClick, PropellerAds, MGID, RichAds, RollerAds, others) (third-party).
## Tech stack & developer support
- Self-hosted PHP-based app (PHP interfaces, KClient PHP) with ClickHouse; Click API, Admin API (key-based), CLI, plugins/custom code; MCP docs page exists. English and Russian docs; GitLab docs repo; Keitaro Academy videos; Trust & Safety page. Compliance certifications: not found.
## Countries, currencies, languages & payouts
- No payouts (tracker). Billing in EUR. Docs EN/RU; site EN. Payment methods/refund policy: FAQ not captured.
## Marketplace / network
- No.
## Pricing
- Individual (yearly billing shown): Starter EUR 40/mo (1 user, 1 domain+SSL), Advanced EUR 72/mo (1 user, 100 domains), Expert EUR 104/mo (up to 5 users, 500 domains). All include online support, onboarding assistance, user scripts, reports, Geo DB, click/admin API, flows monitoring, landing page editor. Business plans on separate page (not captured). Capterra shows $49/mo with free trial (third-party). Server hosting costs extra.
## Reviews
- Capterra: 5.0/5 (5 reviews); pros support, fast reports, automation, docs; cons needs own server, proxy issues, limited Facebook integration. G2: 5.0 (3 reviews; one incentivized). Trustpilot mixed (refund complaint) (third-party).
## Strengths
- Low price at high volume; full data control; flexible custom code; fast reports.
## Weaknesses / watch-outs
- Must host/maintain server; few independent reviews; fewer native ad-platform integrations than cloud trackers; refund complaints on Trustpilot.
## Sources
https://keitaro.io/en/pricing ; https://docs.keitaro.io/en/get-started/manual-installation.html ; https://www.capterra.com/p/214575/Keitaro/ ; https://www.g2.com/products/keitaro-tracker/reviews ; https://uk.trustpilot.com/review/keitaro.io
