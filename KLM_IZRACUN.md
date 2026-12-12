# KLM Izračun – Predviden čas izvedbe naloge (WebNotes + MS Clarity A/B test)

## Povzetek

Ta dokument opisuje izračun predvidenega časa izvedbe celotnega scenarja uporabe z metodo **Keystroke Level Modeling (KLM)** za aplikacijo WebNotes. Izračun je pripravljen za **uspešen tok** (brez napak, brez ponovnovnitve korakov).

Scenarij:
> Uporabnik odpre stran → se prijavi → se registrira → navigira na "Moje beležke" → ustvari nov listek z imenom in 3 alinejami (vsaka z eno besedo) → objavi listek na oglasno desko → gre na oglasno desko → poišče svoj listek → ga všečka.

---

## KLM operatorji (sledi primeru iz naloge)

| Operator | Opis | Čas |
|----------|------|-----|
| **P** (point) | Premikanje miške/pointerja na cilj | 1100 ms |
| **K** (keystroke) | Eno tipkanje znaka (povprečno hitri pisec) | 280 ms / znak |
| **Click** | Klik miške na cilj | 230 ms |

Prihodnji čas za vnos teksta: `P + (280 ms × število znakov)`  
Prihodnji čas za klik: `P + Click = 1100 + 230 = 1330 ms`

---

## Koraki in predvideni čas (uspešen tok)

| # | Korak | Operatorji | Račun | Čas (ms) |
|---|-------|------------|-------|----------|
| 1 | Uporabnik odpre domačo stran `/` | — | Začetna točka | 0 |
| 2 | Klik na gumb "Prijava" na domači strani | P + Click | 1100 + 230 | 1.330 |
| 3 | Klik na povezavo "Registracija" na strani prijave | P + Click | 1100 + 230 | 1.330 |
| 4a | Vpis uporabniškega imena pri registraciji (~10 znakov) | P + K×10 | 1100 + (280×10) | 3.900 |
| 4b | Vpis gesla pri registraciji (~10 znakov) | P + K×10 | 1100 + (280×10) | 3.900 |
| 4c | Klik na gumb "Registracija" | P + Click | 1100 + 230 | 1.330 |
| 5 | Preusmeritev na stran prijave (sistemski odgovor) | — | Brez uporabniške interakcije | 0 |
| 6a | Vpis uporabniškega imena pri prijavi (~10 znakov) | P + K×10 | 1100 + (280×10) | 3.900 |
| 6b | Vpis gesla pri prijavi (~10 znakov) | P + K×10 | 1100 + (280×10) | 3.900 |
| 6c | Klik na gumb "Prijava" | P + Click | 1100 + 230 | 1.330 |
| 7 | Preusmeritev na `/`, klik na "Moje beležke" | P + Click | 1100 + 230 | 1.330 |
| 8 | Klik na gumb "NOV LISTEK" | P + Click | 1100 + 230 | 1.330 |
| 9a | Klik na naslov listka + vpis imena (~10 znakov) | P + K×10 | 1100 + (280×10) | 3.900 |
| 9b | Klik na prvo alinejo + vpis eno-besedne alineje (~5 znakov) | P + K×5 | 1100 + (280×5) | 2.500 |
| 9c | Pritisn Enter za novo alinejo | K | 280 | 280 |
| 9d | Vpis druge eno-besedne alineje (~5 znakov) | K×5 | 280×5 | 1.400 |
| 9e | Pritisn Enter za novo alinejo | K | 280 | 280 |
| 9f | Vpis tretje eno-besedne alineje (~5 znakov) | K×5 | 280×5 | 1.400 |
| 9g | Klik izven listka (shranjevanje / blur) | P + Click | 1100 + 230 | 1.330 |
| 10 | Klik na gumb "Objavi" (pobjavi na oglasno desko) | P + Click | 1100 + 230 | 1.330 |
| 11 | Klik na povezavo "Javna oglasna deska" | P + Click | 1100 + 230 | 1.330 |
| 12 | Poiščanje svojega listka na deski (klic na listič) | P + Click | 1100 + 230 | 1.330 |
| 13 | Klik na gumb "vseček" (srček) na svojem listku | P + Click | 1100 + 230 | 1.330 |

---

## Skupni čas

**Skupno: 39.990 ms ≈ 40,0 sekund**

### Razpreditve po fazi:
| Faza | Čas (ms) |
|------|----------|
| Prijava in registracija (koraki 2–6c) | 17.090 |
| Navigacija in ustvarjanje listka (7–10) | 11.950 |
| Objava in všečkanje na oglasni deski (11–13) | 3.990 |
| **Skupaj** | **39.990** |

---

## Razlike med varianti A, B in C

KLM izračun temelji na **splošnem scenariju**, ki velja za vse tri variante. Varianta lahko vplivajo na čas naslednje way:

| Varianta | Vpliv na čas | Opomba |
|----------|-------------|--------|
| **A** (index.html) | Osnovni čas | Preprosti vmesnik, brez dodatnih korakov. |
| **B** (index_b.html) | + približno 5–10 s | Vmesnik vključuje vodič (tour) z 5 koraki; uporabnik mora vodič zavrniti ali skozi njega iti, kar dolgišČas. |
| **C** (index_c.html) | − približno 3–5 s | Gumb "Ustvari listek" že pripravi listka z 3 alinejami ("Alineja 1/2/3"), kar branje vnosnega časa. |

---

## Vpisi v MS Clarity

Vsaj naslednje dogodke je priporočljivo slediti v Clarity (glej `templates/clarity.html`):

- `page_view` – ogled vsake strani
- `auth_register_start`, `auth_register_success` – registracija
- `auth_login_start`, `auth_login_success` – prijava
- `note_created`, `note_created_success` – ustvarjanje listka
- `note_edited` – urejanje vsebine listka
- `note_publish_click`, `note_published_success` – objava na oglasno desko
- `heart_click`, `heart_toggle_success` – vsečkanje listka
- `notes_variant` (custom property) – A/B test skupina (a / b / c)

Ti dogodki omogočajo razliko med **KLM predvidenim časom** in **stvarno izmerjenim časom** v Clarity (razlika med časom prvega in zadnjega dogodka v sessionu).
