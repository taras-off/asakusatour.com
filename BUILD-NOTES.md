# asakusatour.com — build notes

- Rebuild: `pip install markdown pillow && python3 build.py` → `public/` (Cloudflare output dir, no build command). QA: `python3 tools/qa.py public`.
- Bókun channel: asakusatour.com, id 466124, UUID in `bokun_channel.txt` (created 22 Dec 2026).
- Product: tokyot1, Bókun experience 927064, 32 stops, ~1.5 h audio, start: Asakusa Culture Tourist Information Center, end: Sumida riverside. Languages: EN FR DE IT RU KO (no ES/PL/PT).
- Status 22 Dec 2026: EN master + RU done. To do: FR (vous, run fr_nbsp.py), DE (Sie), IT (tu). Korean site version is on hold (Eugene, 22 Dec 2026).
- Cross-sell: Kyoto (EN FR DE IT RU), Osaka (EN FR RU). No KO page for either, so KO gets no cross-sell block.
- Facts checked 22 Dec 2026: senso-ji.jp (hours, history, events, access), en.hanayashiki.net/fee, en.tokyo-skytree.jp/ticket, tokyotouristinfo.com (terrace 9–22). From secondary sources: lights until ~23:00, Nakamise shop hours. Annual re-check: Dec 2027.
- Traveller experience comes from the Asakusa knowledge base (notes on 26 videos) and is worded as other travellers' experience, never as "we". The guide script is not reproduced.
- Photos: guide IMG folder and tokyot1/kyotot1/osakat1 promo photos. Not used: p27 (CC BY-SA), promo_2.

## Deployment (Dec 2026)
- Live: https://asakusatour.com (EN) and /ru/. Cloudflare Worker `asakusatour-com` deploys `public/` on every push to `main`.
- www -> root 301 (redirect rule), Always Use HTTPS on.
- Zaraz: GA4, TB click events and the consent banner, config adapted from dubrovnikwalk.com.
- Consent-banner language: Zaraz reads `_zaraz_*` keys from localStorage on DOMContentLoaded, before it runs queued `zaraz.set` calls. So the page writes `_zaraz___zarazConsentLanguage` directly; with `zaraz.set` the first visit shows the banner in English.
- Korean is on hold. FR, DE and IT follow after the EN/RU review.

## External audit, 22 Dec 2026 (EN + RU)
- Narita–Asakusa direct Access Express: ¥1,380 / IC ¥1,372 (Ekitan, Navitime, Jorudan). Keisei's tourist table still says ¥1,290 / ¥1,276. Haneda: T3 ¥610 / ¥599, T1-2 ¥650 / ¥635.
- senso-ji.jp: Main Hall closes 20:30, 19:30, 19:00 on 1–3 Jan 2027; goshuin 8:00–16:30; services daily at opening, 10:00, 14:00; White Heron Dance also during Sanja. asakusajinja.jp: Sanja 14–16 May 2027 confirmed.
- Taito City: Information Center luggage service ended 31 Mar 2026; free SGG Club walks in English (Sun Mon Tue Thu Sat, 10:30 and 13:15).
- suijobus.co.jp: Hamarikyu is drop-off only, pier-machine tickets, no sailings in Dec 2026. Asahi: the flame is the company's drive, the tower's top floors are the foam. Nakamise association: stalls from 1688–1735.
- Yearly re-check: New Year closing times (03 tickets, 07 best time), festival dates, fares, SGG days.
- Order form: Bókun preselects English (product default rate) and has no URL parameter for it. Every non-English version needs `pc_hint`, `buy_toast` and `close` in ui_i18n.py.
- Kept on purpose: the product card right after the intro and on the first screens of the home page (network rule).

## Expansion to the Master Editorial Brief, 22 Dec 2026 (EN + RU)
- Every article: 120+ word intro, 3+ tables, 8+ tips, 5+ mistakes, conclusion before "Continue exploring", key in one H2 and in the conclusion. New H2s go after the last PLACE index, so photos stay where they were.
- Legend of the statue (05): senso-ji.jp/about and its chronology. Taken from the temple's site, not from the guide script.
- Edo Taito Traditional Crafts Center: free, 10:00-18:00, closed 2nd/4th Tue (gotokyo, rurubu). Asahi Sky Room: 22F, 10:00-22:00, no reservations, draught beer about 800 yen (Hot Pepper, asakusakanko). Shin-Nakamise: roofed, 380 m. SPACIA X No.1 leaves Asakusa 7:50, about 1 h 50 min to Nikko (tobu.co.jp).
- Tori-no-ichi 2027 (2, 14, 26 Nov) is computed from the 12-day cycle, not from the shrine: confirm in autumn 2027. Sunset table: astral, Tokyo, 15th of each month.
- Maps in 04 are Google Maps directions between public landmarks, not the guide route.

## Scheduled articles (from 4 Jan 2027)
- Queue: `editorial/topic-queue.md`. One article about every 2.5 weeks (Mondays, gaps of 14 and 21 days), written to the Master Editorial Brief, localized into every language that has a folder in `content/`, published straight to `main`.

## 22 Dec 2026: FR, DE and IT launched

- All 8 articles in French (vous), German (Sie) and Italian (tu), written from the EN masters by the localization brief (Google Doc 1GRJAHvtW8fJd5Cj8w_TjuSh8XdFw0nsrMy03pP0tp-s). Korean stays off until the owner says so.
- A new article now needs `content/{en,fr,de,it,ru}/NN-slug.md`, a `PLACE` entry and a `GUIDE_NOTE`/`MENU_EXTRA`-style string for each language.
- Before publishing: `python3 fr_nbsp.py` (French spaces), `python3 tools/check_l10n.py fr de it` (same H2, tables, links and numbers as EN; "00" and rounded dates are expected differences), then build and `tools/qa.py`.
- Terms. FR: hall principal, sanctuaire d’Asakusa, étape, goshuin/sceau. DE: Haupthalle, Asakusa-Schrein, Station, Orakel. IT: padiglione principale, santuario di Asakusa, tappa, predizione.
- The Osaka guide exists only in EN, FR and RU, so DE and IT show the Kyoto card alone.
- The Bókun form preselects English in every language: the hint and toast tell the buyer to choose « Français », „Deutsch“, «Italiano».
