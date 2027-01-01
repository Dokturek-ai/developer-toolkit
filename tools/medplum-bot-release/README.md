# medplum-bot-release

Interní nástroj pro přípravu a ověření vydání libovolné sady sdílených Medplum Botů, kterou schválil repozitář `dokturek-medplum` (dnes eNeschopenka, eRecept a `dekurz-storno`). Obsahuje skill, lokální čtecí MCP server a runbook operátora. Nic nezapisuje, nenasazuje ani nezapíná. Živé čtení Medplumu je vypnuté v kódu.

Od v0.2 server nezná žádný konkrétní Bot. Sadu Botů, jejich otisky a zapojení bere ze schválení v registru `medplumBotApprovals`, způsob spuštění (Subscription, Cron, nebo jen `$execute`), audit a jména tajemství z plánu stávajícího CLI. Nová sada Botů v `dokturek-medplum` proto nepotřebuje změnu tohoto nástroje, jen svou schvalovací cestu tam.

Než začneš, přečti [RISK.md](RISK.md).

## Jak nástroj správně použít

> [!IMPORTANT]
> Nástroj nic nenasazuje. Výsledek `not_proven` znamená, že důkaz chybí, ne že je vše v pořádku. Vydání provádí člověk podle [runbooku](skills/medplum-bot-release/RUNBOOK.md).

| Otázka | Odpověď |
| --- | --- |
| **Kdy ho použít?** | Připravuješ nebo ověřuješ vydání sady Botů, kterou schválil repozitář `dokturek-medplum`. |
| **Kdy ne?** | Píšeš nebo ladíš Bota: použij `medplum-engineering` z marketplace `dokturek-team`. Neschváleného Bota nástroj neposoudí. |
| **Co připravit?** | Konfigurační soubor, čistý checkout `dokturek-medplum` na připnutém commitu, původní ZIP a `run_id`, který vybral člověk. |
| **Co dostaneš?** | Stav vrstev vydání (`pass`, `fail`, `not_proven`, `not_applicable`) s kódem důvodu a podklad pro operátora. |
| **Co zkontrolovat?** | Že `run_id` a commit odpovídají schválení a že každý stav `fail` nebo `not_proven` má dalšího vlastníka. Před zápisem ruční kontroly operátora z runbooku, krok 4. |

Zkopíruj a doplň údaje v lomených závorkách:

```text
/medplum-bot-release:medplum-bot-release
Připrav vydání pro run_id <číslo běhu>, profil <local-synthetic / shared-test>.
Nejdřív ověř schválení a plán. Nic nenasazuj a vypiš, co není doložené.
```

Neznáš `run_id`? Nech si přes `release_list` vypsat schválené běhy a vyber ho sám. Pak následuje `release_get`, `release_plan` a po zásahu operátora `release_verify`.

## Co nástroj nabízí

| Část | Co dělá |
|---|---|
| MCP `release_list` | Vypíše úplná schválení z registru: `run_id`, commit kandidáta, jména Botů a příznak, zda je běh schválený právě jednou. Nevybírá „nejnovější“. |
| MCP `release_get` | Najde `run_id` v registru `seed/eneschopenka/gateway-release.json` (`medplumBotApprovals`) na připnutém commitu checkoutu `dokturek-medplum`. Dokládá schválení z Gitu. |
| MCP `release_plan` | Přečte původní ZIP ze spravované složky, porovná jeho SHA-256 se schválením a spustí stávající CLI: `approve:bot-release --verify-zip` a `deploy:shared-bot --plan-approved-medplum`. Offline, bez přístupových údajů. Ke každému Botu vrátí způsob spuštění (`subscription`, `cron`, `execute`), nastavení auditu a jména tajemství, která operátor předá přes `--set-secret`. |
| MCP `release_verify` | Spojí plán s datovaným záznamem zpětného čtení od operátora. Bez záznamu vrací `not_proven`. Politiky, spouštěče, přejímka a obnova jsou vždy `not_proven`; u sady jen s `$execute` jsou spouštěče a obnova `not_applicable` (`NO_TRIGGERS`). |
| Skill `medplum-bot-release` | Postup pro agenta: pořadí volání, stavy vydání, `HOLD`, předávací záznam. [SKILL.md](skills/medplum-bot-release/SKILL.md) |
| Runbook | Ruční postup operátora: stažení ZIPu, snapshot, výměna, readback, přerušení, obnova. [RUNBOOK.md](skills/medplum-bot-release/RUNBOOK.md) |

Vstup `release_get`, `release_plan` a `release_verify` je jen `run_id` (číslice) a `profile` (`local-synthetic` nebo `shared-test`); `release_list` nebere nic. Další pole, URL, cesty ani příkazy server odmítne. Výstup má `schema_version` `0.2` (v0.1 rozšířené o pole Botů `invocation`, `audit_event_trigger`, `audit_event_destination`, `secrets` a stav `not_applicable` ve vrstvách `triggers` a `restore`): vrstvy `approval`, `target`, `artifact`, `code`, `policy`, `triggers`, `acceptance`, `restore` se stavem `pass`, `fail`, `not_proven`, `not_applicable` a kódem.

Nástroj neumí: nasadit Bota, schválit běh (`--apply`), pozastavit nebo obnovit spouštěče, číst FHIR data, stáhnout ZIP, volat ČSSZ nebo SÚKL. Neschválený Bot (bez záznamu v `medplumBotApprovals`) nástroj neprovede; po sloučení dokturek-medplum PR #136 ho na sdíleném testu odmítne i `deploy:shared-bot`.

## Nová sada Botů

Aby nástroj uměl novou sadu, nic se tu nemění. V `dokturek-medplum` je potřeba:

1. Workflow kandidáta, které sestaví ZIP s Boty, `MANIFEST.json`, politikou každého Bota (`<bot>-access-policy.json`), `audit-policy.json` a případnými šablonami Subscription a Cron.
2. Druh kandidáta v `approve:bot-release` (tabulka `CANDIDATES`) a záznam v `medplumBotApprovals` po review.
3. Případná tajemství v `APPROVED_DEPLOY_SECRETS` (plán je pak vypíše).

Vzorem je `dekurz-storno` (dokturek-medplum PR #135): jeden Bot jen s `$execute`, bez spouštěčů.

## Předpoklady

- Python 3.9+ (systémový `python3` na macOS stačí), jen standardní knihovna.
- `git` a checkout `dokturek-medplum` s remote `github.com/Dokturek-ai/dokturek-medplum`, na commitu z konfigurace, s čistým stromem a `pnpm install --frozen-lockfile` (Node `^22.18.0 || >=24.2.0`, pnpm 10.28.2 podle `package.json` toho repa).
- Pro výměnu na sdíleném testu musí připnutý commit obsahovat kontrolu souborů vydání z dokturek-medplum PR #170 (`f06e175a165c3202434ca3ac746d1b26f5ed6248`). Ověření je v runbooku, krok 0. Nástroj to nehlídá a aktualizace pluginu checkout neposune; se starším commitem zůstává výměna v `HOLD`.
- Pro stažení ZIPu: `gh` přihlášený tvým účtem s právem číst Actions v `dokturek-medplum`. Stahuje operátor, ne MCP.
- Žádný Medplum účet. MCP ho nepotřebuje a nepřijme.

## Nastavení

### Konfigurace serveru (všichni klienti)

1. Vytvoř `~/.config/dokturek/medplum-bot-release.json` podle [clients/config.example.json](clients/config.example.json). Jiné umístění nastavíš proměnnou `MEDPLUM_BOT_RELEASE_CONFIG` v konfiguraci klienta.
2. `medplum_tool_commit` = `git -C <checkout> rev-parse HEAD`. Po každém `git pull` ho změň vědomě.
3. Vytvoř `artifact_dir` a `evidence_dir` s právy `0700`. Sem patří jen původní ZIPy (`<run_id>.zip`) a záznamy readbacku (`<run_id>.<profil>.readback.json`).

### Claude Code

1. `/plugin marketplace add Dokturek-ai/developer-toolkit`
2. `/plugin install medplum-bot-release@dokturek-dev-toolkit`
3. `/mcp` ukáže `plugin:medplum-bot-release:medplum-bot-release` bez přihlášení.

### Codex

1. Přidej blok z [clients/codex.toml](clients/codex.toml) do `~/.codex/config.toml` a uprav cestu. Nic se nepřepisuje automaticky.
2. Spusť `codex` a zkontroluj `/mcp`.

### Claude Desktop

Neověřeno. Stejný stdio server by měl jít přidat do `claude_desktop_config.json`, ale bez smoke testu to netvrdíme.

## Ověření

Bez sítě a bez Medplumu:

```bash
python3 -m unittest discover -s tools/medplum-bot-release/tests -p 'test_*.py' -v
```

Se skutečným CLI nad syntetickým schválením (lokální větev checkoutu `dokturek-medplum` se syntetickým záznamem v registru, nikdy nepushovat):

```bash
MBR_LAB_CONFIG=/cesta/k/lab-config.json MBR_LAB_RUN=900000000001 \
  python3 -m unittest discover -s tools/medplum-bot-release/tests -p 'test_*.py' -k RealCliLab -v
```

Test spouští CLI přes `unshare -rn` (Linux), tedy bez sítě. Očekávaný výsledek: `artifact` `pass ARTIFACT_MATCH`.

V klientovi: zavolej `release_plan` s `run_id` a profilem. Bez konfigurace dostaneš `approval` `not_proven CONFIG_MISSING`, ne chybu serveru.

## Řešení problémů

| Příznak | Pravděpodobná příčina | Co udělat |
|---|---|---|
| `CONFIG_MISSING` | Chybí konfigurační soubor | Vytvoř ho podle příkladu. |
| `CHECKOUT_UNVERIFIED` | Jiný commit, změněné soubory nebo cizí remote | `git status`, srovnej commit s konfigurací. |
| `RUN_UNAPPROVED` | Běh není v registru na připnutém commitu, je tam dvakrát, nebo záznam nemá úplný tvar (každý Bot se svou politikou) | Ověř `run_id` přes `release_list`. Nový běh musí projít schválením v dokturek-medplum. |
| `ARTIFACT_MISSING` | ZIP není ve spravované složce | Stáhni ho podle RUNBOOK.md, krok 1. |
| `ARTIFACT_MISMATCH` | Jiné bajty, původ, kód nebo zapojení | Nepoužívej ZIP. Stáhni původní artefakt znovu. |
| `TOOL_UNAVAILABLE` | Chybí `pnpm`, `node_modules` nebo CLI překročilo 120 s | `pnpm install --frozen-lockfile` v checkoutu. |
| `READBACK_UNAVAILABLE` | Živé čtení je vypnuté, záznam chybí | Operátor uloží záznam podle RUNBOOK.md, krok 5. |

## Odhlášení a odebrání

Nástroj nemá přihlášení ani tokeny. Odebrání:

- Claude Code: `/plugin uninstall medplum-bot-release@dokturek-dev-toolkit`.
- Codex: smaž blok `[mcp_servers.medplum-bot-release]` z `~/.codex/config.toml`.
- Smaž `~/.config/dokturek/medplum-bot-release.json` a složky `artifact_dir` a `evidence_dir`.

## Technické detaily

- Server: `server/medplum_bot_release.py`, MCP přes stdio (JSON-RPC 2.0, řádkově), protokol 2025-06-18.
- Pevné příkazy: `git config/rev-parse/status/show` v checkoutu a dva příkazy `pnpm -s` z kroku 2 runbooku. Bez shellu, minimální prostředí (`PATH`, `HOME`, `MEDPLUM_BASE_URL=https://medplum.test.dokturek.ai`), stderr se zahazuje, stdout se jen parsuje, nikdy nevrací.
- ZIP se před CLI zkopíruje do dočasné složky `0700`. Po běhu se ověří, že se kopie nezměnila, a složka se smaže.
- Limity: ZIP 32 MiB, záznam 64 KiB, výstup CLI 1 MiB, CLI 120 s, git 20 s, zpráva MCP 1 MiB.
- `LIVE_READBACK_ENABLED = False`. Zapnutí je změna kódu s review a úpravou RISK.md.

### Blokátory pro další verzi

1. Izolovaný readback: `verifyApprovedMedplumZip` v `dokturek-medplum` připouští jen cíl `https://medplum.test.dokturek.ai`, takže CLI neumí ověřit izolovaný lokální Medplum. Potřeba je změna v `dokturek-medplum` přes jeho Spec Kit (samostatná větev a PR).
2. Čtecí identita: pro sdílený test není potvrzený účet, který jen čte metadata Botů a bajty Binary. Deploy klient má zápis a do MCP nepatří.
3. Zbytek po D-03. Soubory politik a spouštěčů při zápisu jednotlivého Bota kontroluje `deploy:shared-bot` (dokturek-medplum spec 020) a vlastník 1. 1. 2027 rozhodl, že to pro výměnu na sdíleném testu stačí. Pro produkci rozhodnuto není. Otevřené zůstávají čtyři díry D-03a až D-03d z [RISK.md](RISK.md): zápis nezná zamýšlený `run_id`, neporovnává audit, popis a tajemství, nehlídá úplnost sady a návrat eReceptu přes běh brány soubory neporovnává. Do opravy je hlídá operátor podle runbooku, kroky 0, 4 a 5.
4. Popis vydání: sada Botů, spouštěče a tajemství jsou dnes v kódu `dokturek-medplum` (`CANDIDATES`, `APPROVED_DEPLOY_SECRETS`). Jeden deklarativní soubor na sadu by z nich udělal data a nástroj by je mohl kontrolovat i proti ZIPu. Návrh je mimo tento repozitář.
