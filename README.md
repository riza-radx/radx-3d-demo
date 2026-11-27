# RadX — Prezantim 3D

Dy prezantime në të njëjtën dosje. Të dyja punojnë **offline**, pa npm, pa API, pa CDN.

> **Do të prekësh kodin, ose po punon me një agjent AI?** Fillo nga [AGENTS.md](AGENTS.md) —
> kufizimet, rregullat e kodit dhe kurthet. Ky README është për **prezantuesin**.

| Skedar | Çfarë është |
|---|---|
| **`radx-prezantim.html`** | **Kryesori** — 23 kapituj (13 rrëfim + 10 RadX), me **telefonin gjithë kohës** në ekran që tregon pamjen e shoferit live |
| `radx-demo.html` | Versioni i para, 7 kapituj, pa telefon. E lënë si është |

---

## Si nis

Kliko dy herë **`nis.cmd`** → hapet `http://127.0.0.1:5180/` (prezantimi kryesor).
Versioni i para: `http://127.0.0.1:5180/radx-demo.html`

Për ta ndalur: `Ctrl+C` në dritaren e zezë.

> Nuk hapet me dopio-klik mbi HTML-in (`file://`) — browser-i bllokon modulet. Duhet `nis.cmd`.

---

## Versioni për shitësit e karikuesve

Kliko dy herë **`nis-shites.cmd`**, ose hap `http://127.0.0.1:5180/?per=shites`
(live: `https://radx-3d-demo.vercel.app/?per=shites`).

I njëjti skedar, **15 kapituj** në vend të 23, për një klient që *shet* karikues, jo që i operon.
Ai pyet tri gjëra: a punon me karikuesit e mi, çfarë u jap blerësve të mi, sa fitoj unë.

| # | Kapitulli | Përgjigjet |
|---|---|---|
| 1–7 | shoferi, kablloja, kartela, karikimi, fatura, tre karikues, dashboard-i | pse ka vlerë karikuesi që shet |
| 8 | Karikuesit e tu, gati për RadX | a punon me karikuesit e mi |
| 9–10 | Marka e klientit · Ti je kompania, klientët e tu janë partnerët | çfarë u jap blerësve |
| 11–13 | Çmimi · Paratë · Njoftimet | çfarë bën sistemi për ta |
| 14 | Si fiton ti, edhe pas instalimit | sa fitoj unë |
| 15 | Hapi i parë: karikuesi yt, live | çfarë bëjmë tani (pilot) |

Tastet: `1`…`\` për kapitujt 1–15. Tekstet redaktohen veçmas nga versioni kryesor.

Lënë jashtë me qëllim, sepse nuk i gjetëm në Radx-API: ndarja automatike e fuqisë
dhe zinxhiri i partnerëve pa fund (modeli është kompani → partner, një nivel).
Faqja 14 tregon vetëm mënyrat që sistemi llogarit sot, pa shifra: marrëveshja flitet në takim.

## Kontrollet

| Tast | Çfarë bën |
|---|---|
| `→` / `Space` | kapitulli tjetër |
| `←` | mbrapa |
| `1` `2` … `9` `0` `-` `=` `[` | kërce direkt në kapitujt 1…13 (rrëfimi) |
| `]` `\` `;` `'` `,` `.` `/` `` ` `` `z` `x` | kapitujt 14…23 (seksioni RadX) |
| `F` | ekran i plotë |
| `R` | nis nga fillimi |
| `T` | **shtresa teknike** — shfaq nën tekstin e thjeshtë emrat e vërtetë (OCPP, rate chain, fiskalizim). Fshehur si default |

`T` është për publik teknik që pyet "po konkretisht si?". Në prezantim normal lëre fshehur.

---

## 23 kapitujt

Kapitujt kanë `id` në kod (`CHAPTERS[].id`), dhe logjika e skenës lidhet me `id`,
**jo me indeks** — kështu rendi mund të ndryshojë pa thyer kartën, spinën ose panelin.

**Shoferi**
1. `person` Nis nga njeriu, jo nga sistemi — *foto reale nga rrjeti* + telefoni: harta me pika;
   klikimi (vetë pas 2.4 s, ose me klik mbi telefon) hap **faqen e pikës**
2. `site` Një aplikacion, të gjitha pikat — pamja e gjerë me 3 pika e 3 makina
3. `price` Çmimi dihet përpara — *telefoni: fleta e pikës, 35 L/kWh*
4. `connect` **Pjesa e vetme me dorë** — *interaktiv:* lidh kabllon; karikuesi shkruan `LIDHUR · AFRO KARTELËN`
5. `card` Kartela — dhe energjia nis — karta prek lexuesin **një herë**, pastaj unazë jeshile +
   `✓ E PRANUAR` në karikues dhe `Card accepted` në telefon
6. `appstart` **Ose pa kartelë fare** — rruga e dytë: butoni `Start Charging` në aplikacion

**Karikimi**
7. `charging` Numrat rrjedhin te dy anët
8. `full` Bateria u mbush — vendi jo (10 min pa pagesë, pastaj 4 L/min)
9. `paid` Matja e fundit dhe pagesa
10. `invoice` Fatura del vetë

**Operimi**
11. `shared` Kur karikojnë të gjithë njëherësh — 55 + 52 + 43 = 150 kW
12. `problem` Kur diçka shkon keq
13. `panel` Nga lart: paneli i operatorit

**RadX** (14–23) — `rx-intro` · `rx-brand` · `rx-offer` · `rx-groups` ·
`rx-partners` · `rx-price` · `rx-chargers` · `rx-money` · `rx-alerts` · `rx-scale`.
Telefoni largohet, paneli 3D bëhet kryesori dhe ndryshon faqe.

**Blloku i white label-it (15–18)** është argumenti tregtar, dhe kapitujt lexohen si një i vetëm:

- `rx-brand` **çfarë është** — sipërfaqja është marka e klientit, motori poshtë është RadX
- `rx-offer` **si e ofrojmë** — çfarë merr klienti (logo, ngjyra, emër, domain) dhe çfarë mbajmë ne
- `rx-groups` **grupet** — kompania i ndan klientët në grupe, secili me çmimin dhe portofolin e vet
- `rx-partners` **zinxhiri** — partneri del me markën e vet dhe mund të hapë partnerë nën vete,
  pa fund të caktuar. Paneli i tij vizatohet veçmas (`drawPartnerPage`), sepse thellësia
  nuk hyn dot në skemën e rreshtave.

### Dy rrugët e nisjes

Kapitujt 4→5 janë rruga kryesore: **kablloja lidhet, karta skanohet, karikimi nis.**
Kapitulli 6 tregon rrugën e dytë për kur kartela është harruar: `Start Charging`
nga aplikacioni. Të dyja mbarojnë në të njëjtën gjendje — statusi `Charging` në telefon.

### Momenti interaktiv (kapitulli 4)

Kliko spinën në karikues dhe tërhiqe te unaza jeshile në makinë. **Nuk bllokohesh:**
pas 8 sekondash pa lëvizje lidhet vetë (5 s në pajisje me prekje), dhe çdo kapitull
pas tij e lidh vetë nëse ka ngelur pa lidhur.

---

## Numrat e tregimit — të gjithë në një bllok

Në `radx-prezantim.html`, kërko `NUMRAT E TREGIMIT`:

```js
const TARIFF     = 35;    // L / kWh
const SITE_LIMIT = 150;   // kW, kufiri i pikës
const BATTERY    = 42;    // kWh, bateria e makinës
const SOC_START  = 22;    // % në nisje
const WALLET     = 2400;  // L në portofol
const IDLE_FEE   = 4;     // L / minutë pas grace-it
const GRACE_MIN  = 10;    // minuta pa pagesë pas 100%
const SPEED      = 90;    // 1 sekondë reale = 90 sekonda sesioni
```

Të gjithë numrat në telefon dhe në ekranin e karikuesit rrjedhin nga këta — ndrysho një, ndryshon gjithçka bashkë.

**Tekstet e kapitujve:** bllok `CHAPTERS` — `title`, `body` (gjuhë e thjeshtë), `tech` (shtresa me `T`), `cam`, `look`.
**Ngjyrat:** `:root{}` në CSS (ndërfaqja) dhe `const P = {}` (3D) — të njëjtat vlera në dy vende.
**Ekranet e telefonit:** `<div class="scr" data-s="...">` në HTML; lidhen me kapitujt nga fusha `screen`.

### Sa i madh është teksti

Karta e tekstit dhe fotoja e hapit 1 **zvogëlohen vetë sipas lartësisë së dritares**,
sepse në dritare të ulëta karta e mbulonte foton dhe skenën:

| Lartësia e dritares | Titulli | Teksti | Fotoja |
|---|---|---|---|
| mbi 800 px | 25 px | 14.5 px | gjerësi fikse, 520 px |
| 661–800 px | 23 px | 13.8 px | 39% e lartësisë |
| 521–660 px | 21 px | 13 px | 38% e lartësisë |

Nën 521 px (ose telefon në portret) hyn CSS-i i mobile-it.
Vlerat janë te `radx-prezantim.html`, kërko `LAPTOP / DRITARE E ULET`.

> Nëse prezantimi del në projektor me rezolucion të madh, teksti kthehet vetë
> në përmasën e plotë — zvogëlimi prek vetëm dritaret e ulëta.

### Fotoja e kapitullit 1

Kapitulli 1 hapet me një foto reale nga rrjeti VEGA Charging — `assets/hero-person.jpg`.

Për ta ndërruar **nuk duhet prekur kodi**: zëvendëso atë skedar. Katër prerje
gati janë te `assets/kandidate/` (shih `README.md` atje për tabelën me sekondat):

```powershell
copy /Y assets\kandidate-profili-me-kabllon.jpg assets\hero-person.jpg
```

Raporti i pritur është **720×466**. Në desktop shfaqet me atë raport të saktë;
në mobile fotoja zë shiritin e skenës dhe prehet pak nga anët.
Vendi në kod: `radx-prezantim.html`, kërko `PER TA NDRYSHUAR FOTON`.

### Screenshot-i i vërtetë i panelit (kapitulli 13)

Hidh një screenshot 1600×900 te `assets/dashboard.png` — merret automatikisht.
Pa skedar, vizatohet një panel i imituar (pa error).

---

## Para se të prezantosh

- [ ] **Provo në laptopin që do të prezantosh**, të lidhur me projektorin që do të përdorësh.
- [ ] **Regjistro një MP4 të gjithë kalimit** si rezervë (`Win+Alt+R`). Nëse laptopi bën naze, luan videon.
- [ ] Mirror display (jo *extend*), 16:9.
- [ ] Fik njoftimet (Focus assist) dhe fjetjen e ekranit.
- [ ] `F` ekran i plotë, `R` për të nisur pastër para grupit të radhës.
- [ ] Ushtro kapitullin 4 me maus — i vetmi që kërkon dorë.
- [ ] Vendos nëse `T` do të shfaqet apo jo, sipas sallës.

---

## Struktura

```
radx-3d-demo/
├─ nis.cmd                  ← kliko dy herë
├─ server.js                ← server statik, pa varësi
├─ radx-prezantim.html      ← PREZANTIMI KRYESOR (23 kapituj + telefoni)
├─ radx-demo.html           ← versioni i para (7 kapituj)
├─ assets/dashboard.png     ← (opsional) screenshot-i i vërtetë
└─ vendor/                  ← Three.js r160 lokal + RoomEnvironment
```

Skena është vetëm **primitiva** (box, cylinder, plane, tube) — pa modele `.glb`, pa HDRI.
Reflektimet gjenerohen në kohë reale. Nuk ka asete që mund të mungojnë.

Telefoni është **HTML/CSS mbi canvas-in**, jo 3D — kështu teksti është i lexueshëm në projektor
dhe ekranet e app-it ndryshohen si një faqe web normale.

---

## Hosting (Vercel / Netlify)

Live: **https://radx-3d-demo.vercel.app/** · repo: `github.com/riza-radx/radx-3d-demo`

`vercel.json` bën që `/` të shërbejë `radx-prezantim.html` (nuk ka `index.html` në root).

### Kurthi që na kushtoi një deploy

Vercel-i, kur pa **`server.js` në root**, e ndërtoi projektin si **aplikacion Node**
në vend të faqes statike. Rezultati: `/` kthente HTML-in e saktë, por `vendor/three.module.js`
kthente **404**, kështu që faqja mbetej te ekrani "PO NGARKOHET".

Shenja që e identifikon: trupi i 404-s është `404 — /vendor/three.module.js` —
ai tekst është nga `server.js`, jo nga Vercel. Domethënë serveri lokal po ekzekutohej në cloud.

Zgjidhja: **`.vercelignore`** që përjashton `server.js`, `nis.cmd`, `build-single.js` dhe `dist/`.
Ata i duhen vetëm prezantimit lokal. **Mos e hiq `.vercelignore`.**

### Alternativa: një skedar i vetëm

```bash
node build-single.js
```
Prodhon `dist/index.html` — Three.js i futur brenda, pa asnjë varësi. Tërhiqe
dosjen `dist/` te [app.netlify.com/drop](https://app.netlify.com/drop) dhe merr link
menjëherë, ose `cd dist && npx vercel --prod`. `dist/` është në `.gitignore` —
rigjenerohet, nuk ruhet në repo.

---

## Debug

```js
__demo.goTo(__demo.CH.card, true)   // kërce menjëherë në kapitullin e kartës
__demo.S               // kw, kwh, secs, soc, graceLeft, idleFee, connected, phase
__demo.screen          // ekrani aktual i telefonit
__demo.restart()
```
# radx-3d-demo
