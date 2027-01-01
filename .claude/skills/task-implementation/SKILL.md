---
name: task-implementation
description: Pravi implementacioni plan iz završene analize ili implementira postojeći plan, uz PASSED/NOT PASSED izveštaj. Koristi kada korisnik traži plan implementacije ili izvršenje plana za .tasks/ task, postojeću sesiju ili prosleđen fajl sa kontekstom.
---

# Plan i implementacija taska

Prvo pročitaj `.tasks/AGENTS.md` i fajlove aktivnog taska. Ulaz može biti i
analiza iz ove sesije ili drugi prosleđen fajl. Ako task nema folder, napravi ga
i u `02-analyze.md` sačuvaj bitan kontekst pre nastavka.

## Izaberi režim

| Zahtev i stanje | Režim |
| --- | --- |
| Korisnik izričito traži plan | Plan, pa stani |
| Korisnik izričito traži implementaciju, plan postoji | Implementacija |
| Korisnik izričito traži implementaciju, plana nema | Kratak plan, pa implementacija |
| Režim nije naveden, plana nema | Plan, pa stani |
| Režim nije naveden, plan postoji | Implementacija |

Ako analiza ima pitanje označeno `BLOKIRA`, postavi ga pre nastavka. Ako nema
kriterijuma prihvatanja, izvedi ih iz zahteva i označi kao svoju pretpostavku.

## Režim: plan

Plan pišeš za agenta koji nije video ovu sesiju. Ne menjaj kod.

1. Proveri nalaze analize prema trenutnom kodu; ispravi zastarele.
2. Nađi postojeće obrasce i testove koje treba pratiti.
3. Upiši `03-implementation-plan.md`. Koraci su mali, poređani po zavisnosti i
   svaki ima proveru. Navedi fajlove i ponašanje, ne prepisuj budući kod.

```markdown
# Implementacioni plan: <naziv>

Status: SPREMAN | U TOKU | ZAVRŠEN | BLOKIRAN
Ažurirano: YYYY-MM-DD
Osnova: <commit i postojeće nekomitovane izmene koje su bitne>

## Cilj i granice
## Kontekst koji se mora pročitati   (fajlovi i razlog)
## Pristup                          (izbor i razlog)
## Koraci
- [ ] 1. <šta> — fajlovi: … — AC1 — provera: `…`
## Završna provera                  (komande i ručni scenario)
## Rizici i vraćanje izmena
## Odstupanja                       (popunjava se tokom implementacije)
```

## Režim: implementacija

1. Proveri `git status --short` i da li se kod promenio od osnove plana. Tuđe
   izmene sačuvaj.
2. Radi korak po korak i primeni skillove koji odgovaraju sloju, na primer
   `api-contract-change`. Označi korak tek kada njegova provera prođe.
3. Manje odstupanje primeni i zapiši. Zastani i pitaj ako se menja obim,
   ponašanje koje je korisnik odobrio, ugovor, bezbednost ili podaci.
4. Pokreni završnu proveru i proveri svaki kriterijum prihvatanja posebno.
5. Ažuriraj kanonsku dokumentaciju na koju izmena utiče.
6. Upiši izveštaj. Ne komituj bez zahteva.

## Izveštaj `04-implementation-report.md`

Obavezan je na kraju implementacije, i kada je prekinuta. Prvi red je uvek
tačno `RESULT: PASSED` ili `RESULT: NOT PASSED`.

- `PASSED`: svi kriterijumi su provereni i ispunjeni, a potrebne provere prošle.
- `NOT PASSED`: bilo koji kriterijum nije ispunjen **ili nije proveren**, ili je
  provera pala. Pad za koji dokažeš da je postojao i pre izmene i da nije vezan
  za task navedi posebno; on sam ne obara rezultat.

Nema trećeg ishoda. Nikad ne navodi da je provera prošla ako nije pokrenuta.

```markdown
RESULT: PASSED

# Izveštaj: <naziv>

Datum: YYYY-MM-DD
Commit/stanje: <hash ili „nekomitovano“>

## Sažetak
## Kriterijumi
| ID | Rezultat | Dokaz |
| --- | --- | --- |
| AC1 | PASSED | `komanda` — ishod |
## Provere            (komanda, ishod; i šta nije pokrenuto i zašto)
## Izmenjeni fajlovi
## Odstupanja od plana
## Preostalo          (za NOT PASSED: razlog, šta je pokušano, sledeći korak)
```

Pri ponovnom pokušaju zameni izveštaj važećim stanjem; raniji neuspeh sažmi u
jednoj rečenici ako je koristan. Korisniku prvo javi rezultat, pa najvažnije.
U režimu plana ne pravi izveštaj.
