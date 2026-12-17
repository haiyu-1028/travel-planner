# travel-planner · a travel decision skill

> Stop asking AI for itineraries. Make it decide with you.

A reusable **travel planning/decision skill** for Agent Skills–compatible clients. It asks first, checks real prices second, then gives you 3–5 candidates with the cost of each one attached.

Two independent branches — **China domestic** and **overseas** — covering 13+ trip motivations: photography, snow, sea, mountains, aurora, hot springs, hiking, food, old towns, road trips, exhibitions, concerts, family, diving, desert, plateau, no-man's-land, islands.

<img src="assets/01.png" width="640" alt="travel-planner cover">

## What it actually does

1. **Structured intake — 15 fields in 3 groups.** Motivation, per-person budget, time window, main style, constraints, companions, terrain, camera gear & shooting window, lodging type/budget/priority/hard requirements. Missing a required field → it asks, it does not guess.
2. **Four classes of live data.** Maps & routes, hotel prices, aurora observability (NOAA SWPC Kp + Open-Meteo cloud cover), long-haul transport. Every class has a documented fallback chain; when a source fails it says "not obtained" instead of inventing numbers.
3. **Photography module.** Triggered only when the main style involves shooting. Returns light windows, human-interest subjects, camera positions, composition notes and access logistics — and decides whether the lodging area must sit next to the shooting spot.
4. **Budget & conflict resolution.** Five budget lines; on conflict it gives three options (keep style and overspend / change area to keep budget / change dates) instead of a useless average.
5. **Room-level verification.** A keyword hit is not a room type. The room name must contain `duplex / loft / maisonette / split-level / two-storey / mezzanine` (or 复式/LOFT for Chinese OTAs); the price must be bound to that same row — never the cheapest number on the card.

## Domestic vs. overseas

| | China domestic | Overseas |
|---|---|---|
| Maps | host connector → Amap Web Service | host connector → Google / Apple Maps / OSM |
| Hotel prices | Ctrip domestic (read-only, your login) | Booking / Agoda / Airbnb / Ctrip international |
| Price disclosure | listed from-price, per night, with capture time | domain + currency + tax status (all three required) |
| Rating scale | Ctrip 5-point (Amap POI score not interchangeable) | Booking 10-point / Google 5-point, denominator always stated |
| Tax traps | breakfast/deposit per checkout page | Booking ex-tax, Agoda in-tax, EU city tax, US resort fee |
| Currency | CNY | no self-conversion; platform currency wins, conversions need timestamp + source |
| Entry cost | Amap Key optional | no Amap; Google Maps anti-bot → 3 attempts max, then degrade |
| Extra checks | ID/child policy | passport ≥ 6 months, visa-free stay limit, transit visa |

## Install

```bash
# Claude Code or any Agent Skills client
git clone https://github.com/<your-id>/travel-planner.git ~/.claude/skills/travel-planner
```

For clients with a local skills directory (e.g. Doubao), clone into that directory instead. For anything else, paste `SKILL.md` into the system prompt — no dependencies; live-data ability depends on whether your client ships map/browser tools.

### On a phone

Mobile clients rarely have browser automation or map connectors, so the desktop file degrades into empty promises there. Use the mobile edition instead — **client tools first, your screenshots second, estimates last**:

- [`SKILL-MOBILE.md`](SKILL-MOBILE.md) — full mobile edition: three-tier data path (client tools → screenshots/paste → estimates), max 4 required questions, screenshot intake protocol, portrait output, 9 hard rules.
- The mobile edition deliberately promises nothing it cannot do: no fake permission dialogs, no silent cross-app reading, no guessing that "logging in shows a cheaper price". True cross-app automation needs device permissions shipped by the client app itself.
- [`mobile/quick-prompt.md`](mobile/quick-prompt.md) — condensed paste-in version (~900 characters) for a phone app's custom instructions / memory field.

## Discipline

- No fabricated prices, ratings, review quotes, travel times, weather or aurora probabilities. Unavailable → "not obtained".
- No booking, no payment, no logging in on your behalf; read-only use of sessions you are already signed into.
- Every number carries platform + scale + currency + tax status + capture time.
- API keys are read from the `AMAP_KEY` environment variable only — never written to this repo, never echoed. The repo contains no secrets.

## License

MIT — see [LICENSE](LICENSE).
