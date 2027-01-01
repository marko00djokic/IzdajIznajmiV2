---
name: task-handoff
description: Dopunjava fajlove aktivnog taska izostavljenim kontekstom iz sesije i priprema ih za sledećeg agenta. Koristi kada korisnik traži handoff, završava sesiju ili prebacuje task drugom agentu.
---

# Handoff taska

Cilj: nov agent nastavlja posao samo iz foldera taska, bez ponovnog pitanja na
koje je korisnik već odgovorio. Ne započinji novi rad niti menjaj kod.

1. Pročitaj `.tasks/AGENTS.md` i sve fajlove aktivnog taska. Ako je rad bez
   foldera, napravi ga po tim pravilima.
2. Uporedi fajlove sa sesijom i stvarnim stanjem (`git status --short`, relevantan
   diff, poslednje provere). Traži ono što nedostaje: odluke i razloge, odgovore
   korisnika, odbačene pristupe, neuspele pokušaje, ograničenja i nezavršen rad.
3. Dopuni `02`, `03` i `04` na pravom mestu i ukloni zastarele tvrdnje. Ne menjaj
   ishod u `04` bez nove provere. Ono čega se ne sećaš ili ne možeš da potvrdiš
   označi kao nepoznato; ne rekonstruiši nagađanjem.
4. Napiši `05-handoff.md` iznova, najviše jednu stranu. Linkuj na detalje umesto
   da ih ponavljaš.
5. Pročitaj rezultat kao agent koji prvi put vidi task. Ako sledeći korak nije
   jasan bez ove sesije, dopuni ga.

```markdown
# Handoff: <naziv>

Ažurirano: YYYY-MM-DD
Faza: ANALIZA | PLAN | IMPLEMENTACIJA | ZAVRŠENO
Čeka: <korisnika/agenta i šta>

## Trenutno stanje      (i nekomitovane izmene)
## Sledeći korak        (jedna konkretna radnja)
## Ne ponavljati        (odbačeni pristupi i razlog)
## Zamke i otvorena pitanja
## Pročitati prvo
```

Na kraju korisniku daj kratko šta je dopunjeno i jednu poruku spremnu za
kopiranje, na primer:
`Nastavi task .tasks/2026-01/2026-01-01/ koristeći task-implementation.`
