# 🍺 Prague-stag — Andy's Stag Do

> **Glasgow → Prague · 3–6 September 2026**  
> Nine lads. One groom. Three best men who did all the work.

A single-page stag do website covering everything the group needs — flights, the flat, the tab, the full itinerary, and Andy's stag checklist. Built with plain HTML, CSS, and JavaScript. No frameworks. No build step. Just upload and go.

---

## 🌐 Live site

**[https://kirky5.github.io/Prague-stag/](https://kirky5.github.io/Prague-stag/)**

Share this link in the WhatsApp group. The full itinerary is password protected — give the lads the passphrase separately, not on here.

---

## 📁 Files in this repo

| File | What it is |
|------|------------|
| `index.html` | The entire site — all HTML, CSS, and JavaScript in one file |
| `andy.jpg` | Photo of the groom |
| `airbnb.jpg` | Apartment living room — pool table and Chesterfields |
| `sauna.jpg` | Private sauna on the terrace |
| `Prague City.jpg` | Prague skyline banner image |

---

## 📋 What's on the site

| Section | What it covers |
|---------|---------------|
| **Boarding pass hero** | Live countdown to departure, flight details |
| **The Groom** | Andy's bio, official ratings, Monty's quote |
| **Flights & Getting Around** | EZY3179/EZY3180, parking, airport transfer |
| **The Flat** | Apartment photos, check-in/out, confirmed room split |
| **The Tab** | Who's paid and who owes — live ledger |
| **The Plan** | Full 4-day itinerary — password protected (lads only) |
| **Andy's Checklist** | 9 tasks to complete before Saturday night or forfeit |
| **Prague Survival Guide** | Cash, taxis, tipping, emergencies |

---

## ✏️ Updating the site

All editable content lives in the `DATA` block near the bottom of `index.html`, clearly marked between two comment lines:

```
/* EDIT EVERYTHING IN THIS DATA BLOCK */
...
/* STOP EDITING — rendering code below */
```

Edit directly on GitHub: click `index.html` → pencil icon → make changes → Commit changes. The site redeploys automatically within about 60 seconds.

### Things to update as the trip gets closer

- **Payments coming in** — find `DATA.tab.lads` and update each lad's `paid` value as money arrives
- **Slavia ticket prices** — update the Saturday itinerary stop once confirmed
- **Parking** — confirm carpooling plan in `DATA.travel` once sorted
- **Activity costs** — river cruise (~£37pp) and football tickets to be added to tab once all paid

### Password

The itinerary is locked behind a passphrase stored in the `PASS` variable near the top of the JavaScript block. The hint on the site says "three words, no spaces." Share it with the lads via WhatsApp — keep it out of this repo.

### Checklist

Andy's 9 stag tasks are in `DATA.checklist`. Each lad's ticked items save automatically in their own browser — so everyone can track progress on their own phone independently.

---

## 🚀 Deployment

Hosted on GitHub Pages from the `main` branch root. Any commit to `main` triggers an automatic redeploy, usually live within 60 seconds.

To check status: **Settings → Pages** — shows the live URL and last deployment time.

---

## 👥 The Group

| Name | Role |
|------|------|
| **Andy Jess** | The Stag 🎖️ |
| **Rab** | Best Man · Chief Organiser |
| **Sammy** | Best Man · Brother of the Groom |
| **Monty** | Best Man |
| **Andy Snr** | The Da |
| **Jordan** | Cousin |
| **Craig** | Lad |
| **John** | Uncle |
| **Ludo** | Lad |

---

## 🛏️ Room Split

| Room | Who |
|------|-----|
| Room 1 | Rab + Andy |
| Room 2 | Monty + Ludo |
| Room 3 | Andy Snr + Uncle John |
| Room 4 | Sammy + Jordan |
| Room 5 | Craig (own room) |
| Cinema room | Overflow — start snoring and you're getting punted here |

---

## ✈️ Key Details

| | |
|-|-|
| **Outbound** | EZY3179 · Glasgow (GLA) → Prague (PRG) · Thu 3 Sep · Departs 09:35 · Arrives 12:50 |
| **Return** | EZY3180 · Prague (PRG) → Glasgow (GLA) · Sun 6 Sep · Departs 17:55 |
| **Meet** | 07:00 at Glasgow Airport Departures |
| **Apartment** | Jungmannova 11, Praha 1 — full address in WhatsApp |
| **Apartment cost** | £219pp · Pay Rab via Monzo (see WhatsApp) |
| **River cruise** | ~£37pp · Friday 17:00 · everyone books individually · Andy's covered by group |
| **Football** | Slavia Prague vs Brno · Sat 5 Sep · 14:00 · Sinobo Stadium · Andy's covered by group |
| **Rooftop (optional)** | Generate Rooftop Closing · Sky Lounge 360 · Sat 5 Sep · 15:00–22:00 |
| **Wedding** | Andy & Karen · Enterkine · 3rd October 2026 |

---

## 🎯 Andy's Stag Checklist

Must be completed before Saturday night or the boys decide the forfeit:

1. Kiss a stranger's bald head
2. Hug a MILF
3. Win a press-ups competition
4. Sing on karaoke
5. Get a photo with a blonde, a brunette, and a redhead
6. Get a piggy back from a stranger
7. Get a woman to spank you
8. Get someone to give you a shoulder massage
9. Get the Miners T-shirt signed by 20 girls

---

## 🗓️ Open Items

- [ ] Slavia Prague ticket prices — buy via en.slavia.cz
- [ ] Glasgow parking — confirm Skyport via Holiday Extras, confirm carpooling plan
- [ ] River cruise — individual purchase, cover Andy's as a group
- [ ] Final tab update — add activity costs once all confirmed

---

*Built by Rab, Sammy & Monty — the three best men. Any complaints, take them up with Andy Snr at Primark.*
