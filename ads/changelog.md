# Meta Ads change log

The agent appends one entry per change it makes (newest at the top). Format:

`YYYY-MM-DD HH:MM GST | action | entity (name, ID) | before → after | reason`

---
2026-12-31 GST | no changes | review run | — | 1 live read (get_meta_campaign_details, last_30d, hierarchy): campaign/ad set/2 ads still ACTIVE with no delivery in 30 days (last ~2026-11-15, ~46 days); strict ad set age still 35–65 — no writes; see ads/reports/2026-12-31.md
2026-12-28 GST | no changes | review run | — | 1 live read (get_meta_campaign_details, last_30d, hierarchy): campaign/ad set/2 ads still ACTIVE with no delivery in 30 days (last ~2026-11-15, ~43 days); strict ad set age still 35–65 — no writes; see ads/reports/2026-12-28.md
2026-12-24 GST | no changes | review run | — | 1 live read (get_meta_campaign_details, last_30d, hierarchy): campaign/ad set/2 ads still ACTIVE with zero delivery in 30 days (last ~2026-11-15, ~39 days); strict ad set age still 35–65 — no writes; see ads/reports/2026-12-24.md
2026-12-21 GST | no changes | review run | — | 1 live read (get_meta_campaign_details, last_30d, hierarchy): campaign/ad set/2 ads still ACTIVE with zero delivery in 30 days (last ~2026-11-15, ~36 days); strict ad set age still 35–65 — no writes; see ads/reports/2026-12-21.md
2026-12-17 GST | no changes | review run | — | 1 live read (get_meta_campaign_details, last_30d, hierarchy): campaign/ad set/2 ads all ACTIVE but zero delivery in 30 days (last ~2026-11-15, ~32 days); strict ad set age shows 35–65 vs 35–60 logged — no writes; see ads/reports/2026-12-17.md
2026-12-14 GST | no changes | review run | — | live read (get_meta_campaign_details) failed twice with Meta transient error code 2; 1 cached performance read (30d) shows last delivery still 2026-11-15 (29 days) — no writes; see ads/reports/2026-12-14.md
2026-12-10 GST | no changes | review run | — | 1 live read (get_meta_campaign_details, 30d); live totals match the 11-11→11-15 cache, so delivery has been zero since ~11-15 while everything shows ACTIVE — no writes; see ads/reports/2026-12-10.md
2026-12-07 GST | no changes | review run | — | 1 performance read; data still only to 2026-11-15 (22 days stale), campaign level — no writes; see ads/reports/2026-12-07.md
2026-12-03 GST | no changes | review run | — | 1 performance read; data still only to 2026-11-15 (18 days stale), campaign level — no writes; see ads/reports/2026-12-03.md
2026-11-30 GST | no changes | review run | — | 1 performance read; data only to 2026-11-15 (stale), campaign level — no writes; see ads/reports/2026-11-30.md
2026-11-26 GST | no changes | review run | — | report-only: Adspirer quota 15/15; see ads/reports/2026-11-26.md
2026-11-23 GST | no changes | review run | — | report-only: Adspirer quota 15/15; see ads/reports/2026-11-23.md
2026-11-19 GST | no changes | review run | — | report-only: Adspirer quota 15/15; see ads/reports/2026-11-19.md
2026-11-16 GST | no changes | review run | — | report-only: Adspirer quota 15/15; see ads/reports/2026-11-16.md
2026-11-12 GST | no changes | review run | — | report-only: Adspirer quota 15/15; see ads/reports/2026-11-12.md
2026-11-09 GST | no changes | review run | — | report-only: Adspirer quota 15/15; see ads/reports/2026-11-09.md
2026-10-30 03:35 GST | Advantage+ Audience off | ad set India_Metros_35-60_Website – strict (120251701296170345) | on → off | owner reported 15 junk WhatsApp chats; keep delivery inside the set cities/interests (owner approved)
2026-10-30 03:36 GST | min daily spend removed | ad set India_Metros_35-60_Website – strict (120251701296170345) | set → ₹0 | it blocked lowering the campaign budget
2026-10-30 03:37 GST | campaign daily budget | SobhaCentral_Leads_IN_Oct26 (120251620185690345) | ₹3,000 → ₹2,000 | match the owner-confirmed ₹2,000/day cap (owner approved)
2026-10-30 GST | correction | ad set India_Metros_35-60_Website – strict (120251701296170345) | Advantage+ Audience still shows ON in Ads Manager | the API change reported success but did not hold; the campaign-level Advantage+ setting appears to force it on — owner switching it off in Ads Manager
2026-10-30 GST | owner edit in Ads Manager | ad set India_Metros_35-60_Website – strict (120251701296170345) | age 25–65 suggestion → 35–60 hard control (Advantage+ audience off); added household income (India, top tier) to detailed targeting | cut off-target WhatsApp chats — published by owner
2026-11-02 GST | no changes | review run | — | read-only run (campaign-level data only); see ads/reports/2026-11-02.md
2026-11-02 GST | no changes | owner-requested check run | — | ad-set level read, no writes; push-access check; see ads/reports/2026-11-02-check.md
2026-11-05 GST | no changes | review run | — | report-only: Adspirer quota 14/15; see ads/reports/2026-11-05.md
2026-11-03 GST | owner edit in Ads Manager | ad set India_Metros_35-60_Website – strict (120251701296170345) | Advantage+ placements → Facebook + Instagram only (feed, story, reels, marketplace/explore); Audience Network, Messenger, Threads removed | confirmed via API on 2026-11-07
2026-11-07 GST | diagnosis, no changes | campaign SobhaCentral_Leads_IN_Oct26 | — | spend fell to ~₹3.5k in 7 days (budget ₹14k): account active per Meta support, ads active; likely audience too narrow (reach 3,426 in 7 days). Adspirer quota exhausted until 2026-11-28
