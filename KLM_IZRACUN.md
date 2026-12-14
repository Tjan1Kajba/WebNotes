# KLM Izračun – Predviden čas izvedbe naloge (WebNotes + MS Clarity A/B test)

## Povzetek

Ta dokument opisuje izračun predvidenega časa izvedbe celotnega scenarja uporabe z metodo **Keystroke Level Modeling (KLM)** za aplikacijo WebNotes. Izračun je pripravljen za **uspešen tok** (brez napak, brez ponovne izvedbe korakov) za vse tri variante: **A (originalna)**, **B (vodič)** in **C (stranšna navigacija)**.

Scenarij (poučba 1. točke naloge):
> Uporabnik odpre stran → se registrira → se prijavi → navigira na "Moje beležke" → ustvari nov listek z imenom in 3 alinejami (vsaka z eno besedo) → objavi listek na oglasno desko → gre na oglasno desko → poišče svoj listek → ga všečka.

---

## KLM operatorji (sledi primeru iz naloge)

| Operator | Opis | Čas |
|----------|------|-----|
| **P** (point) | Premikanje miške/pointerja na cilj | 1100 ms |
| **K** (keystroke) | Eno tipkanje znaka (povprečno hitri pisec) | 280 ms / znak |
| **Click** | Klik miške na cilj | 230 ms |

Prihodnji čas za vnos teksta: `P + (280 ms × število znakov)`  
Prihodnji čas za klik: `P + Click = 1100 + 230 = 1330 ms`

Predpostavke:
- Uporabniško ime: ~10 znakov
- Geslo: ~10 znakov (min. 6 znakov, uporabnik vpiše povprečno 10)
- Naslov listka (ime): ~10 znakov
- Enobesedna alineja: ~5 znakov
- Vsi časi so za uspešen tok brez napak

## 1. Splošni koraki (enaki za vse variante A, B, C)

Koraki registracije, prijave in navigacije do osebne beležke so identični vseh treh variant.

| # | Korak | Operatorji | Račun | Čas (ms) |
|---|-------|------------|-------|----------|
| 1 | Uporabnik odpre domačo stran `/` | — | Začetna točka | 0 |
| 2 | Klik na gumb "Prijava" na domači strani | P + Click | 1100 + 230 | 1.330 |
| 3 | Klik na povezavo "Registracija" na strani prijave | P + Click | 1100 + 230 | 1.330 |
| 4a | Vpis uporabniškega imena pri registraciji (~10 znakov) | P + K×10 | 1100 + (280×10) | 3.900 |
| 4b | Vpis gesla pri registraciji (~10 znakov) | P + K×10 | 1100 + (280×10) | 3.900 |
| 4c | Klik na gumb "Registracija" | P + Click | 1100 + 230 | 1.330 |
| 5 | Preusmeritev na stran prijave (sistem) | — | Brez uporabniške interakcije | 0 |
| 6a | Vpis uporabniškega imena pri prijavi (~10 znakov) | P + K×10 | 1100 + (280×10) | 3.900 |
| 6b | Vpis gesla pri prijavi (~10 znakov) | P + K×10 | 1100 + (280×10) | 3.900 |
| 6c | Klik na gumb "Prijava" | P + Click | 1100 + 230 | 1.330 |
| 7 | Preusmeritev na `/`, klik na "Moje beležke" | P + Click | 1100 + 230 | 1.330 |

**Sploški podskupaj: 22.250 ms**

## 2. Varianta A – Originalna stran (index.html)

Varianta A uporablja vodoravno navigacijo z gumbom "NOV LISTEK" v glavi. Listka se ustvari prazna, nato uporabnik vpiše naslov in vsebino.

| # | Korak | Operatorji | Račun | Čas (ms) |
|---|-------|------------|-------|----------|
| 8 | Klik na gumb "NOV LISTEK" (v glavi) | P + Click | 1100 + 230 | 1.330 |
| 9a | Klik na naslov listka + vpis imena (~10 znakov) | P + K×10 | 1100 + (280×10) | 3.900 |
| 9b | Klik na prvo alinejo + vpis prve besede (~5 znakov) | P + K×5 | 1100 + (280×5) | 2.500 |
| 9c | Pritisn Enter za novo alinejo | K | 280 | 280 |
| 9d | Vpis druge besede (~5 znakov) | K×5 | 280×5 | 1.400 |
| 9e | Pritisn Enter za novo alinejo | K | 280 | 280 |
| 9f | Vpis tretje besede (~5 znakov) | K×5 | 280×5 | 1.400 |
| 9g | Klik izven listka (shranitev / blur) | P + Click | 1100 + 230 | 1.330 |
| 10 | Klik na gumb "Objavi" (objava na oglasno desko) | P + Click | 1100 + 230 | 1.330 |
| 11 | Klik na povezavo "Javna oglasna deska" (v glavi) | P + Click | 1100 + 230 | 1.330 |
| 12 | Klik na svoj objavljeni listek na deski | P + Click | 1100 + 230 | 1.330 |
| 13 | Klik na srček ("vseček") na svojem listku | P + Click | 1100 + 230 | 1.330 |

**Podskupaj varianta A: 17.740 ms**  
**Skupni čas varianta A: 22.250 + 17.740 = 39.990 ms ≈ 40,0 sekund**

## 3. Varianta B – Vodič (index_b.html)

Varianta B je enaka varianti A, razen da se na strani beležk samodejno zažene interaktivni vodič (5 korakov). Uporabnik ga mora najprej zapreti (gumb "Zapri vodič") preden nadaljuje z nalogo.

| # | Korak | Operatorji | Račun | Čas (ms) |
|---|-------|------------|-------|----------|
| 8 | Klik na gumb "Zapri vodič" (tour se samodejno zažene) | P + Click | 1100 + 230 | 1.330 |
| 9 | Klik na gumb "NOV LISTEK" (v glavi) | P + Click | 1100 + 230 | 1.330 |
| 10a | Klik na naslov listka + vpis imena (~10 znakov) | P + K×10 | 1100 + (280×10) | 3.900 |
| 10b | Klik na prvo alinejo + vpis prve besede (~5 znakov) | P + K×5 | 1100 + (280×5) | 2.500 |
| 10c | Pritisn Enter za novo alinejo | K | 280 | 280 |
| 10d | Vpis druge besede (~5 znakov) | K×5 | 280×5 | 1.400 |
| 10e | Pritisn Enter za novo alinejo | K | 280 | 280 |
| 10f | Vpis tretje besede (~5 znakov) | K×5 | 280×5 | 1.400 |
| 10g | Klik izven listka (shranitev / blur) | P + Click | 1100 + 230 | 1.330 |
| 11 | Klik na gumb "Objavi" (objava na oglasno desko) | P + Click | 1100 + 230 | 1.330 |
| 12 | Klik na povezavo "Javna oglasna deska" (v glavi) | P + Click | 1100 + 230 | 1.330 |
| 13 | Klik na svoj objavljeni listek na deski | P + Click | 1100 + 230 | 1.330 |

## 4. Varianta C – Stranšna navigacija (index_c.html)

Varianta C uporablja stransko navigacijo. Gumb "Ustvari listek" v stranski vrstici kliče funkcijo `createThreeBulletNote()`, ki enega klika ustvari listka že z tremi prednastavitvenimi alinejami ("Alineja 1 / Alineja 2 / Alineja 3") in preusmeri na `/notes/c/`. Uporabnik nato ureja naslov in vsako alinejo posebej.

| # | Korak | Operatorji | Račun | Čas (ms) |
|---|-------|------------|-------|----------|
| 8 | Klik na "Ustvari listek" (stranska navigacija, ustvari listka z 3 alinejami) | P + Click | 1100 + 230 | 1.330 |
| 9a | Klik na naslov listka + vpis imena (~10 znakov) | P + K×10 | 1100 + (280×10) | 3.900 |
| 9b | Klik na prvo alinejo + vpis prve besede (~5 znakov) | P + K×5 | 1100 + (280×5) | 2.500 |
| 9c | Klik na drugo alinejo + vpis druge besede (~5 znakov) | P + K×5 | 1100 + (280×5) | 2.500 |
| 9d | Klik na tretjo alinejo + vpis tretje besede (~5 znakov) | P + K×5 | 1100 + (280×5) | 2.500 |
| 9e | Klik izven listka (shranitev / blur) | P + Click | 1100 + 230 | 1.330 |
| 10 | Klik na gumb "Objavi" (objava na oglasno desko) | P + Click | 1100 + 230 | 1.330 |
| 11 | Klik na "Javna deska" (stranska navigacija) | P + Click | 1100 + 230 | 1.330 |
| 12 | Klik na svoj objavljeni listek na deski | P + Click | 1100 + 230 | 1.330 |
| 13 | Klik na srček ("vseček") na svojem listku | P + Click | 1100 + 230 | 1.330 |

**Podskupaj varianta C: 19.380 ms**  
**Skupni čas varianta C: 22.250 + 19.380 = 41.630 ms ≈ 41,6 sekund**

### Opomba k variantu C
V izračunu je predpostavljeno, da uporabnik klikne na vsako iz 3 alinej posebej (3 × P+K×5). Na praksi bi lahko uporabnik kliknil enkrat v vsebino in vpisal vse tri besede z Enter med njimi (enako kot pri varianti A), kar bi čas zmanjšalo na približno enako kot varianta A (~40,0 s). Prednost variante C je predvsem v boljšem vidiku funkcij (stranšna navigacija je vedno vidna) in manjši kognitivni bremeni, ne v manjši številki KLM operatorjev.

## 5. Primerjava variant

| Varianta | Sploški del (ms) | Specifični del (ms) | Skupno (ms) | Skupno (s) | Razlika glede na A |
|----------|------------------|---------------------|-------------|------------|-------------------|
| **A** (original) | 22.250 | 17.740 | 39.990 | 40,0 | — |
| **B** (vodič) | 22.250 | 19.070 | 41.320 | 41,3 | +1,3 s |
| **C** (stranška nav.) | 22.250 | 19.380 | 41.630 | 41,6 | +1,6 s |

### Razpredelitev po fazi (varianta A)

| Faza | Koraki | Čas (ms) | Čas (s) |
|------|--------|----------|---------|
| Registracija in prijava | 2–6c | 17.090 | 17,1 |
| Navigacija do beležk | 7 | 1.330 | 1,3 |
| Ustvarjanje listka | 8–9g | 13.520 | 13,5 |
| Objava in navigacija na desko | 10–11 | 2.660 | 2,7 |
| Poiščevanje in vsečkanje | 12–13 | 2.660 | 2,7 |
| **Skupaj** | | **39.990** | **40,0** |

## 6. Sledenje v MS Clarity

Vsaj naslednji dogodki je priporočljivo slediti v Clarity (glej `templates/clarity.html`):

- `page_view` – ogled vsake strani
- `auth_register_start`, `auth_register_success` – registracija
- `auth_login_start`, `auth_login_success` – prijava
- `note_created`, `note_created_success` – ustvarjanje listka
- `note_edited` – urejanje vsebine listka
- `note_publish_click`, `note_published_success` – objava na oglasno desko
- `heart_click`, `heart_toggle_success` – vsečkanje listka
- `notes_variant` (custom property) – A/B test skupina (a / b / c)

Ti dogodki omogočajo primerjavo med **KLM predvidenim časom** in **stvarno izmerjenim časom** v Clarity (razlika med časom prvega in zadnjega dogodka v sessionu).



