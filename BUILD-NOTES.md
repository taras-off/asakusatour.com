# asakusatour.com — build notes

- Rebuild: `pip install markdown pillow && python3 build.py` → `public/` (Cloudflare output dir, no build command). QA: `python3 tools/qa.py public`.
- Bókun channel: asakusatour.com, id 466124, UUID in `bokun_channel.txt` (created 22 Dec 2026).
- Product: tokyot1, Bókun experience 927064, 32 stops, ~1.5 h audio, start: Asakusa Culture Tourist Information Center, end: Sumida riverside. Languages: EN FR DE IT RU KO (no ES/PL/PT).
- Status 22 Dec 2026: EN master + RU done. To do: FR (vous, run fr_nbsp.py), DE (Sie), IT (tu). Korean site version is on hold (Eugene, 22 Dec 2026).
- Cross-sell: Kyoto (EN FR DE IT RU), Osaka (EN FR RU). No KO page for either, so KO gets no cross-sell block.
- Facts checked 22 Dec 2026: senso-ji.jp (hours, history, events, access), en.hanayashiki.net/fee, en.tokyo-skytree.jp/ticket, keisei.co.jp (Narita ¥1,290 / ¥1,276 IC), tokyotouristinfo.com (terrace 9–22). From secondary sources: lights until ~23:00, Nakamise shop hours, Haneda fare, Sanja Matsuri 2027 (14–16 May, confirm on asakusajinja.jp). Annual re-check: Dec 2027.
- Traveller experience comes from the Asakusa knowledge base (notes on 26 videos) and is worded as other travellers' experience, never as "we". The guide script is not reproduced.
- Photos: guide IMG folder and tokyot1/kyotot1/osakat1 promo photos. Not used: p27 (CC BY-SA), promo_2.

## Deployment (Dec 2026)
- Live: https://asakusatour.com (EN) and /ru/. Cloudflare Worker `asakusatour-com` deploys `public/` on every push to `main`.
- www -> root 301 (redirect rule), Always Use HTTPS on.
- Zaraz: GA4, TB click events and the consent banner, config adapted from dubrovnikwalk.com.
- Consent-banner language: Zaraz reads `_zaraz_*` keys from localStorage on DOMContentLoaded, before it runs queued `zaraz.set` calls. So the page writes `_zaraz___zarazConsentLanguage` directly; with `zaraz.set` the first visit shows the banner in English.
- Korean is on hold. FR, DE and IT follow after the EN/RU review.
