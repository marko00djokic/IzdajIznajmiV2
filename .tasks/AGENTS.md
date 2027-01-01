# Radni folderi taskova

Važe i root `AGENTS.md` pravila. Folder taska je zajednička memorija svih
agenata: sledeći agent mora da nastavi rad samo na osnovu fajlova, bez uvida u
prethodnu sesiju.

## Aktivni task

- Kada korisnik navede putanju do fajla ili foldera u `.tasks/`, folder tog
  fajla je aktivni task do kraja sesije ili dok korisnik ne navede drugi.
- Putanja je `.tasks/YYYY-MM/YYYY-MM-DD/`. Za dodatni task istog dana koristi
  `.tasks/YYYY-MM/YYYY-MM-DD-kratak-naziv/`. Jedan folder je jedan task.
- Ako folder nije naveden, ne pogađaj koji je aktivan. Novi folder napravi samo
  kada korisnik to traži ili pokrene `task-analyze`, `task-implementation` ili
  `task-handoff` za posao koji još nema folder.
- Sama putanja, bez druge instrukcije, znači: pročitaj kontekst i nastavi prema
  tabeli „Sledeći korak“. Ne počinji kodiranje bez zahteva za implementaciju.

## Fajlovi

| Fajl | Sadržaj | Ko ga menja |
| --- | --- | --- |
| `01-task.md` | Izvorni zahtev korisnika | Korisnik. Agent ga popunjava samo ako je prazan ili ne postoji, i to korisnikovim rečima |
| `02-analyze.md` | Važeće razumevanje: nalazi, odluke, pitanja, kriterijumi | Svaki agent koji sazna nešto novo |
| `03-implementation-plan.md` | Koraci, provere i napredak | `task-implementation` |
| `04-implementation-report.md` | Ishod `PASSED` ili `NOT PASSED` sa dokazima | `task-implementation` |
| `05-handoff.md` | Kratko trenutno stanje i sledeći korak | `task-handoff` |

Pravi samo fajlove koji su potrebni. Dodatni materijal dobija sledeći slobodan
broj, na primer `06-api-response-samples.md`, i link iz `02-analyze.md`.

Redosled čitanja: `01`, `05` ako postoji, `02`, pa `03` i `04` kada su potrebni.

## Sledeći korak

| Stanje | Radnja |
| --- | --- |
| Postoji `01`, nema `02` | `task-analyze` |
| `02` ima otvorena blokirajuća pitanja | postavi ih korisniku |
| `02` je spreman za plan, nema `03` | predloži `task-implementation` za plan |
| `03` nije završen | predloži `task-implementation` za implementaciju |
| `04` je `NOT PASSED` | pročitaj razlog i predloži nastavak |
| `04` je `PASSED` | prijavi da je task završen |

## Održavanje bez posebne naredbe

Dok je task aktivan, ažuriraj fajlove čim se promeni razumevanje ili stanje, a
najkasnije pre završnog odgovora. Ne traži dozvolu i ne čekaj `task-handoff`.

- Nova činjenica, odluka, ograničenje ili odgovor korisnika ide u
  `02-analyze.md`, čak i kada se pojavi tokom implementacije.
- Završen korak i odstupanje od plana idu u `03-implementation-plan.md`.
- `02-analyze.md` opisuje **važeće** stanje. Zastarelu tvrdnju ispravi na mestu;
  promenu odluke zabeleži u odeljku „Odluke“ sa razlogom. Ne vodi dnevnik sesije.
- Razdvoji proverenu činjenicu (sa putanjom ili komandom), pretpostavku i
  odluku korisnika. Pretpostavku nikad ne upisuj kao odluku.
- Neposredno pre upisa ponovo pročitaj fajl. Drugi agent ga je možda menjao;
  njegov sadržaj spoji, ne prepisuj.
- Ako nema ničeg novog, ne menjaj fajl.
- U odgovoru jednom rečenicom navedi koje si fajlove taska ažurirao.

Kod ima prednost nad starim nalazom u tasku. Trajno znanje o sistemu pripada
kanonskom dokumentu u `docs/`, ne samo ovde; za prenos koristi `docs-sync`.

## Privatnost

Repozitorijum je javan, pa su folderi taskova u `.gitignore` i ostaju lokalni.
Ne upisuj tajne, tokene ni lične podatke korisnika. Ne dodaj ih u Git bez
izričitog zahteva. `git clean -x` bi ih obrisao.
