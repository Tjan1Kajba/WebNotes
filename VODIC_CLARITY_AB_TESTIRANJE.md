# VODIC: Integracija MS Clarity in A/B testiranje za WebNotes

Projekt: **WebNotes** (FastAPI)  
Datum: 12.12.2026  
Variante: **a, b, c**

## 1. Pregled rešitve

WebNotes že vsebuje logiko za A/B testiranje s tremi varianti (`a`, `b`, `c`), ki se naključno dodeljujejo preko piškotka `notes_variant` ob prijavi (33,33 % vsaka). Ta rešitev doda:

1. **MS Clarity sledjenje** na vseh straneh.
2. **Sledjenje dogodkov (Custom Events)** za ključne korake v scenariju.
3. **Ločeno zbiranje podatkov za vsako varianto** preko Clarity custom lastnosti.
4. **KLM izračun** predvidenega časa izvedbe naloge (glej `KLM_IZRACUN.md`).
5. **Pilotno tabelo** za beleženje stvarnih časov in uspešnosti (glej `PILOT_TABELA.md`).
6. **Navodilo za preverjanje prenosa podatkov** v Clarity.

## 2. Datoteke v rešitvi

| Datoteka | Namemb |
|----------|--------|
| `templates/clarity.html` | MS Clarity snippet + JavaScript za sledjenje dogodkov |
| `templates/footer.html` | Vključuje `clarity.html` na vseh straneh |
| `templates/login.html` | Sledjenje `login_start`, `login_success` |
| `templates/register.html` | Sledjenje `register_start`, `register_success` |
| `templates/header.html` | Sledjenje `note_created`, `note_created_success` |
| `templates/index.html` | Varianta A – sledjenje objave listka |
| `templates/index_b.html` | Varianta B – sledjenje objave listka |
| `templates/index_c.html` | Varianta C – sledjenje objave in ustvarjanje 3-alinejskega listka |
| `templates/public_board.html` | Sledjenje klikov na srček (`heart_click`) |
| `KLM_IZRACUN.md` | Keystroke Level Model – predviden čas |
| `PILOT_TABELA.md` | Tabela za pilotno izvajanje in beleženje časov |

## 3. Namestitev MS Clarity

### 3.1 Vstavite svoj Clarity Project ID

Odprite `c:\Users\Tjan\Desktop\WebNotes\templates\clarity.html` in zamenjajte `YOUR_CLARITY_PROJECT_ID` z vašim praviim ID-jem iz Clarity naslova (npr. `abc123def456`).

### 3.2 Kje je Clarity naložen

Koda je v `footer.html`, ki se vključi v **vse** predloge (home, login, register, notes, board, profile, itd.). To zagotavlja, da se Clarity naloži vsakič, ko uporabnik odpre katerokoli stran.

### 3.3 Kako functionira sleditev variant

JavaScript v `clarity.html` prebere piškotek `notes_variant` in ga pošlje Clarity-ju kot custom lastnost:

```javascript
clarity("set", "notes_variant", notesVariant);  // "a", "b" ali "c"
clarity("set", "ab_test_group", notesVariant);
```

V Clarity lahko nato filtrirate sessions po varianti in primerjajte med njimi.

## 4. Sledenje dogodkov (Events / Smart Events)

### 4.1 Seznam sledjenih dogodkov

| Dogodek (event) | Kje se sproja | Opis |
|-----------------|---------------|------|
| `page_view` | Vsakal strata | Ogled strani s poti |
| `auth_register_start` | `register.html` | Klik na "Registracija" |
| `auth_register_success` | `register.html` | Uspešna registracija (AJAX odgovor) |
| `auth_login_start` | `login.html` | Klik na "Prijava" |
| `auth_login_success` | `login.html` | Uspešna prijava (AJAX odgovor) |
| `note_created` | `header.html` | Klik na "NOV LISTEK" |
| `note_created_success` | `header.html`, `index_c.html` | Uspešno ustvarjen listka |
| `note_edited` | Vse notes strani | Urejanje vsebine listka (blur) |
| `note_publish_click` | Vse notes strani | Klik na "Objavi" |
| `note_published_success` | Vse notes strani | Uspešna objava na oglasno desko |
| `heart_click` | `public_board.html` | Klik na srček |
| `heart_toggle_success` | `public_board.html` | Uspešno togglanje srčka |

### 4.2 Kako dodati novo sledjenje

V katerekoli predlogo dodajte atribut `data-clarity-event`:

```html
<button data-clarity-event="moje_ime_dogodka" data-clarity-props='{"kljuc": "vrednost"}'>Moj gumb</button>
```

JavaScript v `clarity.html` samodejno poslovi dogodek ob kliku.

### 4.3 Smart Events in Goals v Clarity

V Clarity vmesniku (`clarity.microsoft.com`):

1. Pojdite v **Settings → Goals**.
2. Ustvarite cilje (goals) za: `auth_login_success`, `note_published_success`, `heart_toggle_success`.
3. Ustvarite **Smart Events** za kombinacije dogodkov.
4. Uporabite **Filters → notes_variant** za primerjanje varianti a, b, c.

## 5. Ločeno zbiranje podatkov za varianto a, b in c

Ker je varianta že shranjena v piškotku `notes_variant` in pošljena Clarity-ju kot custom lastnost, podatki so **samodejno ločeni po variantah**.

### 5.1 Kako filtrirati po variantah v Clarity

1. Pojdite na **Clarity → Sessions**.
2. Kliknite **Add filter** → izberite custom property `notes_variant`.
3. Izberite vrednost `a`, `b` ali `c`.
4. Pogledajte posnetke (session recordings) samo za izbrano variant.

### 5.2 Razliko med varianti

| Varianta | Predlog | Značilnosti |
|----------|---------|-------------|
| **a** | `index.html` | Klasicen seznam listkov, brez dodatnega vodiča. |
| **b** | `index_b.html` | Vključen interaktivni vodič (tour) z 5 koraki. |
| **c** | `index_c.html` | Stranska vrstica, gumb "Ustvari listek" z 3 pripravljenimi alinejami. |

## 6. Preverjanje, da se podatki pravilno prenašajo

### 6.1 Koraki preverjanja

1. Zaženite aplikacijo (`python main.py` ali Docker).
2. Odprite stran v brskalniku.
3. Odprite **Developer Tools → Console** in najdite zapise `[Clarity Event]`.
4. Potrdite, da se prikazujejo dogodki: `page_view`, `login_start`, `register_start`, itd.
5. Pojdite v Clarity dashboard in pričekajte 5–10 minut, da se sessions pojavi.
6. Preverite, da custom property `notes_variant` ima vrednost `a`, `b` ali `c`.

### 6.2 Če podatki ne prikazujejo

| Možna vzroka | Rešitev |
|--------------|---------|
| Project ID ni nastavljen | Vstavite pravi ID v `clarity.html` |
| Clarity skripta se ne naloži | Preverite Console za napake, preverite mrežno povezavo |
| Dogodki se ne šljejo | Preverite, da je `clarity` definiran pred klicem `trackClarityEvent` |
| Piškotek `notes_variant` manjk | Prijavite se (variant se dodeljuje ob prijavi) |

## 7. Merjenje izvedbe aktivnosti na strani

MS Clarity **ne meri časa izvajanja posameznih nalog** izravnega – on beleži sessions, klikke, scrolle, rage clicks, dead clicks itd.

**Za merjenje časov nalog je potrebno ročno merjenje**, kot je opisano v nalogi 3b:

- Uporabite sekundarno ali mersko orodje v brskalniku.
- Beležite čas od začetka (odprtje strani) do konca (klik na srček na oglasni deski).
- Uporabite tabelo v `PILOT_TABELA.md`.

## 8. Načrt preusmerjanja uporabnikov na stran A ali B (ali C)

### 8.1 Obstojča mehanizem (že v main.py)

Ob prijavi se naključno (33,33 %) dodeli ena iz treh variant:

```python
response.set_cookie(
    key="notes_variant",
    value=random.choice(NOTES_VARIANTS),  # "a", "b", "c"
    ...
)
```

Piškotek velja dokler se uporabnik ne odjavi ali se cuya ne poteče (24 ur).

### 8.2 Kako zagotoviti, da uporabniki ne vidijo alternative

1. **Piškotek je vezan na sejo** – variant se spremeni le ob novem prijavi.
2. **Brež posameznega vpliva na drugi variant** – vsaka varianta ima svoj predlog (`index.html`, `index_b.html`, `index_c.html`), ki se renderja na strežniški strani.
3. **Uporabnik ne ve, da obstajajo druge varianti** – ker je vmesnik enoten z osebo, razen cosmetic razlik (tour, sidebar).

### 8.3 Priporočeni načrt za testiranje

| Korak | Opis |
|-------|------|
| 1 | Uporabnik pride na domačo stran, se registrira ali prijavi. |
| 2 | Ob prijavi se mu naključno dodeli varianta (a / b / c). |
| 3 | Vsi nadaljnji klikki ostajajo v isti variant, ker je piškotek shranjen. |
| 4 | Uporabnik ne vidi alternative, ker je vedno na isti URL (`/notes/`), le da se renderja različna predloga. |

## 9. Ali lahko uporabniki testirajo na lastnih napravah?

**Da, lahko.** Razlogi:

- Aplikacija je responsivna (Bootstrap) in deluje na desktopu in mobilnih napravah.
- MS Clarity beleži sessions napriek napravi.
- Vsak uporabnik dobja svoj naključno dodeljen variant preko piškotka.
- Ni potrebno, da jih alguje spremljač, ker je scenarij jasno definiran.

**Priporočilo:** Oba člana skupine naj izvede pilot na lastni napravi (brez spremljanja), nato pa analizirajo razlike med realnim in KLM časom.

## 10. Celotna zaporedna naloga (scenarij)

Kot je zahtevano, vsak uporabnik izvede naslednje:

1. Odpre stran (`/`).
2. Se prijavi (ali se registrira, če nima računa).
3. Navigira na stran **Moje beležke** (`/notes/`).
4. Ustvari nov listek s svojim imenom in **3 alinejami**, vsaka z eno besedo.
5. Objavi listek na **oglasno desko** (`/board/`).
6. Gre na oglasno desko.
7. Poišče svoj listek.
8. Ga všečka (klik na srček).

## 11. Kako začeti (korak po korak)

1. **Vstavite Clarity Project ID** v `templates/clarity.html`.
2. **Zaženite aplikacijo**: `python main.py` ali `docker-compose up`.
3. **Oba člana skupine** se registrirajo / prijavijo in izvedejo scenarij.
4. **Beležite čase** v `PILOT_TABELA.md`.
5. **Primerjajte** realne čase s KLM izračunom (`KLM_IZRACUN.md`, predvideno ~40 s).
6. **V Clarity** filtrirajte po `notes_variant` in primerjajte variante a, b, c.
7. **Ustvarite Goals** v Clarity za `note_published_success` in `heart_toggle_success`.

## 12. Dodatne datoteke za oceno

- `KLM_IZRACUN.md` – podrobni izračun predvidenega časa (39.990 ms ≈ 40 s)
- `PILOT_TABELA.md` – pripravljena tabela za beleženje 2 pilotnih uporabnikov

