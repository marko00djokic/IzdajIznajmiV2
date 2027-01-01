# AI agent alati

Ovaj projekat koristi Serena MCP za semantički rad sa codebase-om i mali skup
projektnih skillova. Podržani su Codex i Claude Code.

| Namena | Codex | Claude Code |
| --- | --- | --- |
| Projektna pravila | `AGENTS.md` (root i ugnježdeni) | isti `AGENTS.md` fajlovi |
| Projektni skillovi | `.agents/skills/` | `.claude/skills/` |
| Poziv skill-a | `$api-contract-change` | `/api-contract-change` |
| Serena MCP | `.codex/config.toml` | `.mcp.json` |
| OpenAlex i Semantic Scholar MCP (samo PIR) | korisnički `~/.codex/config.toml` | `.mcp.json` |

## Claude Code i `AGENTS.md`

Claude Code od verzije 2.1.277 direktno čita `AGENTS.md`, ali podrazumevano samo
ako u radnom direktorijumu ili iznad njega nema `CLAUDE.md`, `.claude/CLAUDE.md`
ni `CLAUDE.local.md`. Zato ih u ovom repou ne dodajemo; ni lokalni
`CLAUDE.local.md`. Ugnježdeni `AGENTS.md` učitava se kada Claude otvori fajl iz
tog direktorijuma alatom Read, ne i kroz shell komandu, pa root pravila traže da
se pročita eksplicitno. Starija verzija se ažurira sa `claude update`.

## Preduslovi i instalacija

Repo pin-uje Node.js `20.19.5` kroz `.nvmrc`. Serena zahteva `uv`:

```bash
uv tool install -p 3.13 serena-agent
serena init
```

Serena MCP konfiguracija, projektni LSP jezici (`php`, `vue`, `typescript`) i
skillovi već su verzionisani, pa za skillove nema posebne instalacije.

Posle prve instalacije ili promene MCP/skill konfiguracije restartuj agenta da
učita nove alate. Claude Code pri prvom pokretanju traži odobrenje za servere iz
`.mcp.json`; status se proverava komandom `/mcp`. OpenAlex i Semantic Scholar
nisu potrebni za razvoj aplikacije i mogu se odbiti ako se ne radi na PIR-u.
OpenAlex zahteva autentifikaciju; posle odobrenja je pokreni kroz `/mcp`.

## Kada koristiti Serenu

Serena je preporučena kada rezultat zavisi od semantike koda, naročito za:

- pronalaženje klase, metode, komponente ili store/service simbola;
- pronalaženje referenci, implementacija i call-site-ova pre izmene ugovora;
- praćenje toka kroz Vue stranicu/store/service i Laravel rutu/controller/model;
- rename, izdvajanje ili refactor simbola koji prelazi granice fajlova;
- dijagnostiku nepoznatog ili složenog ponašanja pre implementacije.

Ne koristi Serenu samo radi jednostavnog listanja fajlova, tačne tekstualne
pretrage, čitanja Markdown/config fajla ili male lokalne izmene bez odnosa među
simbolima; za to su `rg` i direktno čitanje brži i jasniji.

## Projektni skillovi

| Skill | Namena | Poreklo |
| --- | --- | --- |
| `task-analyze` | Poslovna i tehnička analiza kroz razgovor, bez kodiranja | projektni |
| `task-implementation` | Plan za novog agenta ili izvršenje plana sa izveštajem | projektni |
| `task-handoff` | Dopuna i priprema konteksta za sledećeg agenta | projektni |
| `task-consult` | Kratka pojašnjenja iz postojećeg konteksta | projektni |
| `docs-sync` | Usklađivanje dokumentacije sa kodom i odlukama | projektni |
| `api-contract-change` | Promena ugovora kroz backend, oba frontend adaptera, testove i dokumentaciju | projektni |
| `laravel-best-practices` | Eloquent, migracije, queue, validacija i security pravila | [laravel/boost](https://github.com/laravel/boost) `0b4c7bb` |
| `vue-testing-best-practices` | Vitest, Vue Test Utils i Playwright obrasci | [vuejs-ai/skills](https://github.com/vuejs-ai/skills) `198f0cd` |
| `diagnosing-bugs` | Dijagnostika teških bagova kroz pouzdanu reprodukciju | [mattpocock/skills](https://github.com/mattpocock/skills) `558baad` |

Spoljni skillovi su pod MIT licencom i prilagođeni su projektu: Boost pravila su
renderovana iz Blade šablona, uklonjene su reference na neinstalirane alate, a
okidač za `diagnosing-bugs` je sužen na teške bagove. `AGENTS.md` ima prednost
nad skillom.

- Menjaj verziju u `.agents/skills/`, pa iste fajlove prenesi u
  `.claude/skills/`. Direktorijumi moraju ostati identični.
- Spoljni skill ažuriraj samo ručno: pregledaj upstream diff, zadrži navedena
  prilagođavanja i upiši novi commit u tabelu.
- Ne pokreći `php artisan boost:install` bez pregleda izlaza. Može da napravi
  `CLAUDE.md` i izmeni `AGENTS.md` i MCP konfiguraciju.
- Novi skill dodaj tek kada se isti propust ili postupak ponavlja.

## Rad na taskovima sa više agenata

Folder `.tasks/YYYY-MM/YYYY-MM-DD/` sadrži zajednički kontekst jednog taska.
Uobičajen tok je:

1. Upiši zahtev u `01-task.md` i prosledi putanju agentu uz `task-analyze`.
2. Kada je analiza `SPREMNO ZA PLAN`, pokreni `task-implementation` za plan.
3. Novom agentu prosledi folder uz `task-implementation` za izvršenje plana.
4. Po potrebi koristi `task-consult` za pojašnjenja, `task-handoff` pri promeni
   agenta i `docs-sync` za prenos trajnih odluka u dokumentaciju.

Manji task ne mora da prođe sve korake. Nazive fajlova, održavanje i sledeći
korak određuje [`.tasks/AGENTS.md`](../../.tasks/AGENTS.md). Folderi taskova su u
`.gitignore` jer je repozitorijum javan; agent u drugom worktree-u ili u cloud-u
zato ih ne vidi dok mu se ne proslede.

## Planiranje

Kada je plan potreban određuje root [`AGENTS.md`](../../AGENTS.md). Koristi se
plan mode alata, a za task iz `.tasks/` fajl `03-implementation-plan.md`. Značajna, teško
reverzibilna odluka beleži se kao ADR u
[`docs/02-architecture/decisions/`](../02-architecture/decisions/README.md).

OpenSpec je ranije korišćen za jednu promenu. Direktorijum `openspec/` zadržan
je kao istorijski zapis na koji se poziva PIR dokumentacija; njegovi skillovi su
uklonjeni, a CLI nije potreban.

## Provera setupa

```bash
node --version
serena --version
serena project health-check .
codex mcp list    # Codex
claude mcp list   # Claude Code
diff -r .agents/skills .claude/skills
```

Očekivano je da Serena health-check prijavi uspešan rad simbolskih alata,
lista MCP servera korišćenog agenta prikaže `serena`, a `diff` ne ispiše ništa.
Claude Code prikazuje projektne servere kao neodobrene
dok ih korisnik ne prihvati.

Zvanična uputstva: [Serena Quick Start](https://github.com/oraios/serena#quick-start),
[Codex MCP konfiguracija](https://developers.openai.com/codex/mcp),
[Claude Code memory](https://code.claude.com/docs/en/memory) i
[Claude Code skills](https://code.claude.com/docs/en/skills).
