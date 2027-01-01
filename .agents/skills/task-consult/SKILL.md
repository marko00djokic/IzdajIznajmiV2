---
name: task-consult
description: Kratak i jednostavan odgovor na pitanje iz postojećeg konteksta, bez opsežne analize koda i bez izmena. Koristi kada korisnik traži brzo pojašnjenje o tasku, sesiji ili prosleđenom fajlu ili tekstu.
---

# Brza konsultacija

- Prva rečenica je direktan odgovor. Zatim dodaj samo razlog ili primer koji je
  potreban, obično do pet rečenica ukupno.
- Piši jednostavno i objasni stručni pojam ako ga moraš upotrebiti. Bez uvoda,
  dugih listi i nepozvanih predloga.
- Koristi sesiju, prosleđen tekst ili fajl i, ako je task aktivan, njegove
  fajlove. Ne istražuj codebase. Dozvoljena je jedna ciljana provera kada bi
  odgovor bez nje verovatno bio pogrešan.
- Ako kontekst nije dovoljan, reci šta znaš, šta ne znaš i predloži
  `task-analyze` za dublju proveru. Ne nagađaj.
- Jasno označi kada je odgovor zaključak, a ne potvrđena činjenica.
- Ne menjaj kod ni dokumentaciju. Ako korisnik u razgovoru donese novu odluku za
  aktivni task, upiši samo nju u `02-analyze.md` prema `.tasks/AGENTS.md`.
