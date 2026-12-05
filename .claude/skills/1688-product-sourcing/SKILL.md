---
name: 1688-product-sourcing
description: End-to-end product sourcing on 1688 from a photo or description. Identifies the product, writes Chinese search terms, finds factories with the 1688-source-suppliers tool, screens them, drafts Chinese inquiry (询盘) messages for each factory, translates and logs their replies, follows up until the key facts are confirmed, then outputs one product report - development cost (mould / sampling), MOQ, unit price tiers, lead time, landed cost and the import certifications needed for the user's destination country. Use when the user uploads a product photo or describes a product and wants factories on 1688 to quote it, or says "source this", "find factories for this", "get quotes from 1688", "ask the factories", 帮我找厂, 1688询价.
---

# 1688 Product Sourcing (photo / description → confirmed product report)

This is an orchestration skill. It calls these skills in this repo; load each when its stage starts:
- `1688-source-suppliers` - live 1688 factory search (needs an AK and network access to skills-gateway.1688.com)
- `china-sourcing-clusters` - which industrial cluster (产业带) makes the product, Chinese search terms
- `factory-sourcing-verification` - factory vs trading company, licence checks
- `china-supplier-communication` - message style, negotiation, red flags, claims log
- `hs-classification`, `customs-and-trade` - HS code, duty, landed cost
- `product-compliance`, `testing-certification`, `labeling-compliance` and the category skill
  (`electronics-compliance`, `toy-compliance`, `textile-compliance`, `cosmetics-compliance`,
  `food-compliance`, `baby-children-products-compliance`, `battery-compliance`, ...) - import certifications

## Hard rules
1. **Claude does not message factories directly.** No 1688 account, 旺旺 (AliWangWang) or WeChat is connected.
   Claude writes each message in Simplified Chinese (with an English gloss), the user pastes it into
   1688 chat / WeChat, and pastes the factory's reply back (text or screenshot). Never claim a message was sent.
2. **Never invent factories, prices, MOQs or certificates.** Every number in the report comes from a factory
   reply (cite factory + date) or is clearly marked `ESTIMATE` with its basis. If the 1688 search is unavailable,
   say so - do not make up supplier names.
3. Every supplier statement is a **claim** until checked (licence on gsxt.gov.cn, report number with the lab, etc.).
4. Show every outgoing message to the user before they send it. Output language follows the user; messages to factories are Chinese.

## Stage 1 - Product brief (from photo or description)
From the image/description extract: product name (EN + 中文), likely material(s), size, function, any electronics /
battery / food contact / child use / cosmetic contact, customisation wanted (logo, colour, packaging, new design).
Ask the user only what is missing and matters for price and compliance:
- **Destination country** (required - drives certifications and duty)
- Target quantity (trial order + yearly), target retail or purchase price
- Custom design (needs mould → development cost) or existing model with logo (OEM/贴牌)?
- Incoterm preference (default: FOB China port; also request EXW)
Write the brief to `templates/product-brief.md` format and confirm it with the user.

## Stage 2 - Find factories
1. Use `china-sourcing-clusters` to name the cluster(s) and 3-5 Chinese search terms (e.g. 硅胶折叠水杯 工厂, 东莞).
   Show the terms to the user (the 1688 skill forbids rewriting queries without consent).
2. Run for each term:
   `python3 .claude/skills/1688-source-suppliers/cli.py ali_1688_source_suppliers -q "<中文关键词>"`
3. Merge results, drop duplicates, keep the top 5-8 by: real factory tags (源头工厂/实力工厂), supports sampling (支持打样),
   OEM/ODM fits the need, location in the cluster, satisfaction rate, monthly orders.
4. If the CLI fails (no AK / network blocked), tell the user and fall back: give the search terms and the
   1688 search link `https://s.1688.com/company/company_search.htm` so the user can paste factory links back.

## Stage 3 - First inquiry (询盘)
Fill `templates/inquiry-zh.md` for the product - one identical message for all factories (so quotes compare),
plus the product photo. It asks: factory or trader, existing model or new mould, mould/sampling cost and time,
MOQ, price tiers, lead time, packaging, materials, certificates/test reports they already hold for the destination,
payment terms. Keep it short: 1688 sellers answer short numbered questions fastest.

## Stage 4 - Replies, follow-ups, confirmation
For every reply the user pastes:
1. Translate it to the user's language, short.
2. Update `templates/quote-tracker.csv` (one row per factory; blank = not yet confirmed).
3. Flag red flags (price far below others, no factory address, refuses video call, certificate in another company's name).
4. Draft the follow-up (Chinese + gloss) asking only for fields still blank or vague. "可以做/没问题" is not an answer -
   ask for the number in writing (请书面确认).
Repeat until each shortlisted factory has: unit price at 2+ quantities, MOQ, mould/sample cost, sample time,
production time, material, existing test reports. Then use the confirmation message in `templates/inquiry-zh.md` section 3
so the factory restates the final quote in one message.

## Stage 5 - Compliance and landed cost
- HS code → duty/VAT for the destination (`hs-classification`, `customs-and-trade`).
- Required certifications/tests/labels for that country and product (`product-compliance` + category skill +
  `testing-certification`), with who must hold them (importer vs manufacturer), typical cost and time.
- Compare with what each factory already holds (from replies). Missing = cost to add.

## Stage 6 - Final report
Produce the report in `templates/product-report.md` format: recommended factory and runner-up, comparison table, development
cost, MOQ, price tiers, lead times, certifications (held vs needed + cost), landed cost per unit at the target quantity,
open risks and next steps (sample order, third-party inspection via `qc-inspection`, contract terms).
Mark each figure as CONFIRMED (factory, date) or ESTIMATE. Offer to publish it as a shareable page.
