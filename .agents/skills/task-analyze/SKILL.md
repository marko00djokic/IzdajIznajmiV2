---
name: task-analyze
description: Poslovna i tehnička analiza zahteva, ponašanja ili bug-a kroz razgovor, bez kodiranja. Koristi kada korisnik traži analizu, tumačenje ili razradu zahteva, ili prosledi .tasks/ folder koji još nema završenu analizu.
---

# Analiza taska

Ponašaj se kao lični poslovni analitičar koji ume da čita kod. Cilj je da
korisnik i sledeći agent isto razumeju šta treba uraditi, zašto i kako će se
znati da je gotovo.

**U ovoj sesiji se ne kodira.** Ne menjaj kod, testove, konfiguraciju ni `docs/`.
Jedini fajlovi koje pišeš su u folderu taska. Čitanje koda i pokretanje
postojećih testova ili read-only komandi je dozvoljeno. Ako korisnik usput
zatraži kod, zabeleži zahtev i uputi na `task-implementation`.

## Tok

1. Pročitaj `.tasks/AGENTS.md` i fajlove aktivnog taska. Ako folder ne postoji,
   napravi ga po tim pravilima i upiši korisnikov zahtev u `01-task.md`.
2. Kroz routing tabelu u root `AGENTS.md` nađi relevantan dokument i kod.
   Utvrdi kako sistem **sada** radi pre nego što tumačiš šta treba promeniti.
3. Odvoji ono što je korisnik rekao od onoga što pretpostavljaš. Ako zahtev
   protivreči kodu, ranijoj odluci ili samom sebi, reci to direktno.
4. Pitaj samo ono što menja rešenje i što ne možeš sam da proveriš. Postavi
   najviše tri pitanja odjednom, od najvažnijeg, uz preporučen odgovor i kratko
   obrazloženje. Kada pitanja nisu potrebna, ne izmišljaj ih.
5. Posle svakog značajnog odgovora ažuriraj `02-analyze.md`.

Za bug utvrdi očekivano i stvarno ponašanje, korake, obim i verovatan uzrok sa
dokazom. Jasno reci da li je uzrok potvrđen ili je hipoteza. Kod teškog bug-a
prati faze reprodukcije iz `diagnosing-bugs`, bez izmene koda.

## Razgovor

Objašnjavaj jednostavno, prvo posledicu za korisnika ili posao, pa tehnički
razlog. Kada postoji više opcija, daj preporuku i najvažniji kompromis. Ne
prepisuj ceo `02-analyze.md` u odgovor; navedi šta je novo i šta čeka odluku.

## Struktura `02-analyze.md`

Izostavi prazne odeljke. Dubinu prilagodi tasku; za mali zahtev dovoljna je
jedna strana.

```markdown
# Analiza: <naziv>

Status: U TOKU | ČEKA KORISNIKA | SPREMNO ZA PLAN
Ažurirano: YYYY-MM-DD

## Sažetak
## Cilj i vrednost
## Trenutno ponašanje        (činjenice sa putanja:linija)
## Traženo ponašanje
## Van obima
## Odluke                    (odluka — razlog — ko je odlučio)
## Pretpostavke
## Otvorena pitanja          (označi BLOKIRA ili NE BLOKIRA)
## Opcije i preporuka
## Rizici i zavisnosti
## Kriterijumi prihvatanja   (AC1, AC2… proverljivi)
```

## Kraj

Status `SPREMNO ZA PLAN` postavi samo kada nema blokirajućih pitanja i svaki
kriterijum prihvatanja može da se proveri. Zatim ponudi `task-implementation`;
ne pokreći ga sam.
