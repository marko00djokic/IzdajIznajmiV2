---
name: docs-sync
description: Usklađuje projektne Markdown fajlove sa kodom i donetim odlukama i održava njihovu strukturu. Koristi kada korisnik traži ažuriranje konteksta ili dokumentacije, proveru zastarelosti, ili prenos trajnih odluka iz završenog taska u docs/.
---

# Usklađivanje dokumentacije

Kod, migracije, konfiguracija i testovi su izvor istine. Menjaj samo
dokumentaciju; ako je kod pogrešan, prijavi neslaganje umesto da ga popravljaš
ili da bug opišeš kao nameravano ponašanje.

## Obim

- Podrazumevano: aktivni task i trenutni Git diff. Ako ih nema, pitaj za oblast.
- Ceo projekat proveravaj samo na izričit zahtev. Tada prvo prikaži listu
  neslaganja po važnosti, pa popravljaj oblast po oblast.

## Tok

1. Pročitaj `docs/AGENTS.md` i `docs/02-architecture/source-of-truth.md`, a za
   aktivni task i `.tasks/AGENTS.md` sa fajlovima taska.
2. Za svaku promenu ili odluku nađi jedan kanonski dokument. Njega ažuriraj, a sa
   drugih mesta linkuj. Novi dokument pravi samo ako tema nema svoje mesto.
3. Proveri tvrdnje prema kodu: rute, polja, komande, env nazive, putanje,
   statuse i nazive skillova. Datum provere menjaj samo za ono što je zaista
   provereno.
4. Iz taska prenesi samo trajno znanje: ponašanje, ugovor, odluku i njen razlog,
   operativnu posledicu. Tok rada ostaje u tasku. Ne prenosi neimplementirano
   kao implementirano i ne linkuj na `.tasks/`, jer nije u repozitorijumu.
5. Značajnu, teško reverzibilnu odluku zabeleži kao ADR. Praćeni status menjaj u
   `.ai/memory/project-status.md` samo ako se zaista promenio.
6. Ukloni duplikate i zastarele delove u okviru obima. Istorijski dokument
   premesti u `docs/09-archive/` i popravi linkove. Brisanje ili veće
   premeštanje strukture prvo predloži korisniku.
7. `AGENTS.md` fajlove drži kratkim: samo pravila koja agentu stalno trebaju,
   detalji idu u `docs/`.

## Provera

```bash
php ops/check-docs-links.php
diff -r .agents/skills .claude/skills
git diff --check
```

Na kraju navedi šta je ažurirano, koja neslaganja koda i dokumentacije ostaju i
šta čeka odluku korisnika.
