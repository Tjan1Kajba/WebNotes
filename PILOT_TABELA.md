# Pilotna izvajanja – beleženje uspešnosti in časov (WebNotes A/B test)

## Navodila za izvajanje

1. Oba člana skupine samostojno izvedejo celoten scenarij na lastni napravi (brez spremljanja, če je to mogoče).
2. Za vsakega uporabnika beležite **variant (a / b / c)**, ki ji je bil naključno dodeljen (piškotek `notes_variant`).
3. Zmerite čas s sekundarjo ali s pomočjoMS Clarity sesij (posnetki zaslona).
4. Zabeležite ali je naloga **uspešna** (vse koraki zaključeni) ali **neuspešna**.
5. V primeru neuspešnosti zabeležite kam je prišlo do prekinitve.
6. Shranite posnetek zaslona (Clarity) za kasnejšo analizo.

---

## Tabela za beleženje

| Uporabnik | Datum | Naprava (desktop/mobilni) | Varianta (a/b/c) | Uspešnost | Realni čas (s) | KLM predvideno (s) | Razlika (realno − KLM) | Opombe / kjer je prišlo do težave | Clarity sesija ID | Posnetek shranjen |
|-----------|-------|---------------------------|------------------|-----------|----------------|--------------------|------------------------|-----------------------------------|-------------------|-------------------|
| Član 1 | | | | Uspešno / Neuspešno | | 40,0 | | | | Da / Ne |
| Član 2 | | | | Uspešno / Neuspešno | | 40,0 | | | | Da / Ne |

---

## Primer izpolnjene vrstice

| Uporabnik | Datum | Naprava | Varianta | Uspešnost | Realni čas (s) | KLM predvideno (s) | Razlika | Opombe | Clarity sesija ID | Posnetek |
|-----------|-------|---------|----------|-----------|----------------|--------------------|---------|--------|-------------------|----------|
| Ana K. | 12.12.2026 | Desktop | b | Uspešno | 52,3 | 40,0 | +12,3 | Vodič v varianti B je dalgokratil za ~8 s | clarity-12345 | Da |

---

## Analiza razlika (po izvajanju)

| Vprašanje | Odgovor |
|-----------|---------|
| Kolikšna je povprečna razlika med realnim in KLM časom? | _s-popni_ |
| Ali so realni časi doljši od KLM? | Da / Ne |
| Kateri koraki so v praksi najdlžji? | _npr. urejanje listka, iskanje na oglasni deski_ |
| Ali varianta B (s tour-om) znašno dlje traja? | Da / Ne |
| Ali podatki v Clarity pravilno pripadajo posamezniki variantam? | Da / Ne |

---

## MS Clarity – kako preveriti prenos podatkov

1. Pojdite na [clarity.microsoft.com](https://clarity.microsoft.com) in izberite svoj projekt.
2. V razdelku **Sessions** najdite sessions s svojim `notes_variant` custom property-jem.
3. Preverite, da se dogodki (`clarity("event", ...)`) prikazujejo v razdelku **Events** / **Smart Events**.
4. Ustvarite **Goals** za ključne konverzije:
   - `note_published_success` – uspešna objava listka
   - `heart_toggle_success` – uspešno všečkanje
   - `auth_login_success` – uspešna prijava
5. Primerjajte medsebojno variante a, b, c po številu doseženih goals.
