# 🦍 KING PONG — Summer Tournament 2026

Een live, gedeelde toernooi-app in retro Donkey Kong stijl. Iedereen die dezelfde URL opent ziet dezelfde live stand — realtime gesynchroniseerd via Firebase.

**Toernooi:** 1 mei 2026 → 6 september 2026 (Grand Finale)
**Formaat:** Round-robin + top 4 playoffs

---

## ⚡ Quick start (totaal ~15 min)

### Stap 1: Firebase project aanmaken (~5 min)

1. Ga naar **[console.firebase.google.com](https://console.firebase.google.com)** en log in met je Google account.
2. Klik **Add project** → naam: `king-pong` (of wat je wil) → **Continue**.
3. Disable Google Analytics (niet nodig) → **Create project** → wacht ~30 sec → **Continue**.
4. In het project dashboard, klik het **`</>`** web-icoon ("Add an app").
5. Geef een nickname (bv. "king-pong-web") → klik **Register app**.
6. Je ziet nu een code-blok met `const firebaseConfig = { ... };` — **dit ga je zo nodig hebben**, hou de tab open.
7. Linkermenu → **Build → Realtime Database** → **Create database**.
8. Kies een locatie (bv. **europe-west1** voor België/EU) → **Next**.
9. Kies **Start in test mode** → **Enable**.

> ⚠️ **Test mode** geeft 30 dagen iedereen lees/schrijf rechten. Voldoende om te starten. Zie verder hoe je dat aanscherpt.

### Stap 2: GitHub Pages deploy (~3 min)

1. Maak een nieuwe repo op GitHub (bv. `king-pong`).
2. Upload `index.html` (sleep het bestand op de repo pagina, of gebruik git).
3. **Settings → Pages → Source:** branch `main`, folder `/ (root)` → **Save**.
4. Na 1-2 min staat de site live op `https://<jouw-username>.github.io/king-pong/`.

### Stap 3: Firebase config in de app (~1 min)

1. Open je live URL.
2. Je ziet een **"FIREBASE SETUP REQUIRED"** scherm.
3. Ga terug naar Firebase, kopieer het volledige `firebaseConfig` object (van `const` t/m `};`).
   - Of: Project settings (gear icoon) → scroll naar **Your apps** → kopieer config van daar.
4. Plak in het tekstvak → klik **SAVE CONFIG**.
5. De app reload en je ziet **"LIVE SYNC ACTIVE"** met groen lampje. ✅

### Stap 4: Scorekeeper-paswoord instellen (~30 sec)

1. Bovenaan staat **"VIEWER MODE — Login as scorekeeper"** → klik daarop.
2. Eerste keer: kies een paswoord. Je bent nu scorekeeper.
3. Deel deze URL met je vrienden — zij blijven in viewer mode en kunnen wel registreren maar geen scores wijzigen.

---

## 👥 Wie kan wat?

| Actie | Iedereen | Scorekeeper |
|---|---|---|
| Registreren (naam, e-mail, karakter kiezen) | ✅ | ✅ |
| Stand, schema en bracket bekijken | ✅ | ✅ |
| Schedule genereren | ❌ | ✅ |
| Scores invoeren / wijzigen | ❌ | ✅ |
| Spelers verwijderen, alles resetten | ❌ | ✅ |

> Iedereen die het paswoord kent kan scorekeeper worden. Bewaar het zoals je een wifi-paswoord zou bewaren — niet super geheim, maar niet in de groepschat.

---

## 🔒 Security rules aanscherpen (aanbevolen na 1-2 weken)

Test mode laat iedereen iets schrijven. Voor een vriendentoernooi is dat oké, maar als je het netter wil:

1. Firebase Console → **Realtime Database → Rules** tab.
2. Vervang door:

```json
{
  "rules": {
    "tournament": {
      ".read": true,
      ".write": true,
      "meta": {
        "adminPasswordHash": {
          ".write": "!data.exists() || newData.exists()"
        }
      }
    }
  }
}
```

3. Klik **Publish**.

Dit houdt het simpel: lezen en schrijven mag, maar het paswoord-veld kan niet zomaar verwijderd worden zodra het is ingesteld. Voor strengere regels (alleen jij mag schrijven) heb je Firebase Authentication nodig — overkill voor een vriendentoernooi.

---

## 🎮 Hoe spelen?

1. Iedereen opent de URL en klikt **JOIN** — naam, e-mail, karakter kiezen.
2. Wanneer alle spelers ingeschreven zijn, logt de scorekeeper in en klikt **GENERATE SCHEDULE** op de PLAYERS pagina.
3. Na elke gespeelde match: scorekeeper opent SCHEDULE, tikt op de match-kaart, vult de score in, klikt **SAVE**. → iedereen ziet het direct.
4. Als alle round-robin matches gespeeld zijn, verschijnt **START PLAYOFFS** op de standings pagina.
5. De top 4 belandt automatisch in de bracket: SF1 = #1 vs #4, SF2 = #2 vs #3.
6. Winnaar van de finale = **KING PONG** 👑 → verschijnt op de troon op de homepage.

---

## 🧮 Regels

- **Win = 3 punten, verlies = 0** (geen gelijkspel in pingpong).
- **Tiebreakers:** punten → puntensaldo → meeste gewonnen punten → onderling resultaat.
- Sets/punten per match zijn jullie eigen afspraak (bv. best of 3, naar 21). De app slaat enkel de eindscore op.

---

## ❓ Troubleshooting

**"SYNC ERROR — CHECK DB RULES"**
→ Je Realtime Database rules zijn te strikt of de database is niet aangemaakt. Ga naar Firebase → Realtime Database → check dat hij bestaat en in test mode staat.

**"CONFIG INVALID"**
→ Het `firebaseConfig` object miste een veld. Belangrijk: `databaseURL` moet erbij staan. Als die ontbreekt, heb je vergeten de Realtime Database aan te maken vóór je config te kopiëren. Maak hem aan, kopieer config opnieuw.

**Vrienden zien een leeg scherm**
→ Heb je hen de juiste URL gestuurd? Ze hoeven NIET het Firebase setup-scherm te zien. Als ze dat wel zien, betekent het dat jij je config niet hebt opgeslagen vóór hen de link te sturen, of dat ze een gecached versie van de site uit een vorige sessie zien. **Belangrijk:** de Firebase config zit in jouw browser's localStorage. Voor anderen zit hij niet automatisch in hun browser. Daarom embed je hem best rechtstreeks in de HTML.

**Permanente oplossing: config in HTML**
Plak je config rechtstreeks in `index.html`, vlak boven de eerste `<script type="module">` regel:

```html
<script>
  window.__KINGPONG_CONFIG = {
    apiKey: "AIza...",
    authDomain: "king-pong-xxxxx.firebaseapp.com",
    databaseURL: "https://king-pong-xxxxx-default-rtdb.europe-west1.firebasedatabase.app",
    projectId: "king-pong-xxxxx",
    storageBucket: "king-pong-xxxxx.appspot.com",
    messagingSenderId: "...",
    appId: "..."
  };
</script>
```

Commit + push naar GitHub. Nu hoeft niemand iets in te stellen — iedereen die de URL opent ziet meteen de live stand. ⚠️ Deze keys zijn publiek en horen ook publiek te zijn (zo werkt Firebase web SDK), maar combineer dat dus met goede security rules.

---

## 🪙 Reset

Onderaan de PLAYERS tab (alleen zichtbaar voor scorekeeper) zit een rode **RESET EVERYTHING** knop. Vraagt twee keer bevestiging. Wist alles voor iedereen.

---

★ *IT'S ON LIKE DONKEY KONG* ★
