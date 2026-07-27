# 🍺 Prague-stag — Andy's Stag Do

> **Glasgow → Prague · 3–6 September 2026**  
> Nine lads. One groom. Three best men who did all the work.

A single-page stag do website covering everything the group needs — flights, the flat, the tab, the full itinerary, and a booking checklist. Built with plain HTML, CSS, and JavaScript. No frameworks. No build step. Just upload and go.

---

## 🌐 Live site

**[https://kirky5.github.io/Prague-stag/](https://kirky5.github.io/Prague-stag/)**

Share this link in the WhatsApp group. The itinerary section is password protected — give the lads the passphrase separately, not on here.

---

## 📁 Files in this repo

| File | What it is |
|------|------------|
| `index.html` | The entire site — all HTML, CSS, and JavaScript in one file |
| `andy.jpg` | Photo of the groom |
| `airbnb.jpg` | Apartment living room photo |
| `sauna.jpg` | Private sauna on the terrace |
| `Prague City.jpg` | Prague skyline banner image |

---

## ✏️ Updating the site

All editable content lives in the `DATA` block near the bottom of `index.html`, clearly marked between two comment lines:

```
/* EDIT EVERYTHING IN THIS DATA BLOCK */
...
/* STOP EDITING — rendering code below */
```

You never need to touch the HTML structure or the CSS — everything on the page is driven from that one data block. Edit directly on GitHub by clicking `index.html` → pencil icon → Commit changes. The site redeploys automatically within about 60 seconds.

### Things to update as the trip gets closer

- **Payments coming in** — find `DATA.tab.lads` and update each lad's `paid` value as money arrives
- **Room split** — update `DATA.stay` once the floor plan comes through from the host
- **Slavia ticket prices** — update `DATA.booking` once confirmed
- **Parking** — confirm carpooling plan and update `DATA.travel`
- **Activity costs** — add the final river cruise and football costs to the tab once everyone's paid

### Password

The itinerary is locked behind a passphrase. It's stored in the `PASS` variable near the top of the JavaScript section. Share the password with the lads via WhatsApp — keep it out of this repo since it's public.

---

## 🚀 Deployment

Hosted on GitHub Pages from the `main` branch root. Any commit to `main` triggers an automatic redeploy. Changes are usually live within 60 seconds.

To check deployment status: go to the repo → **Settings** → **Pages** → the banner at the top shows the live URL and last deployment time.

---

## 👥 The group

| Name | Role |
|------|------|
| **Andy Jess** | The Stag 🎖️ |
| **Rab** | Best Man · Organiser |
| **Sammy** | Best Man · Brother of the Groom |
| **Monty** | Best Man |
| **Andy Snr** | The Da |
| **Jordan** | Cousin |
| **Craig** | Lad |
| **John** | Uncle |
| **Ludo** | Lad |

---

## ✈️ Key details

| | |
|-|-|
| **Outbound** | EZY3179 · Glasgow → Prague · Thu 3 Sep · Departs 09:35 |
| **Return** | EZY3180 · Prague → Glasgow · Sun 6 Sep · Departs 17:55 |
| **Meet** | 07:00 at Glasgow Airport Departures |
| **Apartment** | Jungmannova 11, Praha 1 — details in WhatsApp |
| **Apartment cost** | £219pp |

---

*Built by Rab, Sammy & Monty — the three best men. Any complaints, take them up with Andy Snr at Primark.*
