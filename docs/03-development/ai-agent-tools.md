# AI agent alati

Ovaj projekat koristi Serena MCP za semantički rad sa codebase-om i zvanični
OpenSpec CLI/skill workflow za spec-driven planiranje većih promena. Podržani
su Codex i Claude Code. OpenSpec trenutno nije MCP server; njegovi skill-ovi se
generišu posebno za svaki alat.

| Namena | Codex | Claude Code |
| --- | --- | --- |
| Projektna pravila | `AGENTS.md` (root i ugnježdeni) | isti `AGENTS.md` fajlovi |
| OpenSpec skill-ovi | `.agents/skills/` | `.claude/skills/` |
| Poziv skill-a | `$openspec-propose` | `/openspec-propose` |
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

Repo pin-uje Node.js `20.19.5` kroz `.nvmrc`. Serena zahteva `uv`, a OpenSpec
Node.js `20.19.0+`.

```powershell
# Serena
uv tool install -p 3.13 serena-agent
serena init

# OpenSpec
npm install -g @fission-ai/openspec@latest
openspec update
```

Serena MCP konfiguracija i projektni LSP jezici (`php`, `vue`, `typescript`)
već su verzionisani. OpenSpec struktura, konfiguracija i core skill-ovi
za oba alata takođe su verzionisani, pa se `openspec init` ne ponavlja na svakom
checkout-u. Skill fajlovi su generisani: ne menjaj ih ručno, već ih posle
nadogradnje CLI-ja osveži sa `openspec update` i pregledaj diff. `init` i
`update` mogu da izmene i globalni profil u `~/.config/openspec/config.json`.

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

## Kada koristiti OpenSpec

OpenSpec je preporučen pre pisanja koda kada promena ima makar jednu od ovih
osobina:

- nova funkcionalnost ili značajna promena korisničkog ponašanja;
- zahtev je nejasan ili postoji više podjednako validnih rešenja;
- promena prelazi frontend/backend granicu ili menja API/data ugovor;
- utiče na auth/security/KYC, realtime, search ili deploy arhitekturu;
- predstavlja breaking promenu, migraciju ili veći refactor;
- zahteva jasan trag odluka i acceptance scenarije pre implementacije.

Koristi `openspec-explore` za read-only istraživanje problema i opcija,
`openspec-propose` za kompletan predlog, `openspec-update-change` za doradu
predloga, `openspec-apply-change` tek nakon pregleda predloga, a
`openspec-archive-change` kada je implementacija završena i proverena.
`openspec-sync-specs` prenosi delta specifikacije u glavne bez arhiviranja.
Ispred imena ide `$` u Codex-u, a `/` u Claude Code-u. Za mali lokalizovani
bug, mehaničku izmenu ili copy/docs-only korekciju OpenSpec obično nije potreban.

Za veću brownfield promenu redosled je:

1. Serena potvrđuje postojeće simbole, reference i tok izvršavanja.
2. OpenSpec beleži cilj, scenarije, design odluke i zadatke.
3. Implementacija prati odobreni change i postojeća `AGENTS.md` pravila.
4. Testovi i ručni E2E scenario potvrđuju rezultat pre arhiviranja change-a.

## Provera setupa

```powershell
node --version
serena --version
serena project health-check .
codex mcp list    # Codex
claude mcp list   # Claude Code
openspec --version
openspec context --json
openspec list --json
```

Očekivano je da Serena health-check prijavi uspešan rad simbolskih alata,
lista MCP servera korišćenog agenta prikaže `serena`, a OpenSpec komande razreše
root ovog repozitorijuma. Claude Code prikazuje projektne servere kao neodobrene
dok ih korisnik ne prihvati.

Zvanična uputstva: [Serena Quick Start](https://github.com/oraios/serena#quick-start),
[OpenSpec Quick Start](https://github.com/Fission-AI/OpenSpec#quick-start),
[Codex MCP konfiguracija](https://developers.openai.com/codex/mcp),
[Claude Code memory](https://code.claude.com/docs/en/memory) i
[Claude Code skills](https://code.claude.com/docs/en/skills).
