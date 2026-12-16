# medplum-bot-release

Interní nástroj pro přípravu a ověření vydání osmi Botů eNeschopenky z repozitáře `dokturek-medplum`. Obsahuje skill, lokální čtecí MCP server a runbook operátora. Nic nezapisuje, nenasazuje ani nezapíná. Živé čtení Medplumu je ve v0.1 vypnuté v kódu.

Než začneš, přečti [RISK.md](RISK.md).

## Co nástroj nabízí

| Část | Co dělá |
|---|---|
| MCP `release_get` | Najde `run_id` v registru `seed/eneschopenka/gateway-release.json` (`medplumBotApprovals`) na připnutém commitu checkoutu `dokturek-medplum`. Dokládá schválení z Gitu. |
| MCP `release_plan` | Přečte původní ZIP ze spravované složky, porovná jeho SHA-256 se schválením a spustí stávající CLI: `approve:bot-release --verify-zip` a `deploy:shared-bot --plan-approved-medplum`. Offline, bez přístupových údajů. |
| MCP `release_verify` | Spojí plán s datovaným záznamem zpětného čtení od operátora. Bez záznamu vrací `not_proven`. Politiky, spouštěče, přejímka a obnova jsou ve v0.1 vždy `not_proven`. |
| Skill `medplum-bot-release` | Postup pro agenta: pořadí volání, stavy vydání, `HOLD`, předávací záznam. [SKILL.md](skills/medplum-bot-release/SKILL.md) |
| Runbook | Ruční postup operátora: stažení ZIPu, snapshot, výměna, readback, přerušení, obnova. [RUNBOOK.md](skills/medplum-bot-release/RUNBOOK.md) |

Vstup každého nástroje je jen `run_id` (číslice) a `profile` (`local-synthetic` nebo `shared-test`). Další pole, URL, cesty ani příkazy server odmítne. Výstup odpovídá kontraktu `evidence.schema.json` v0.1 z předávacího balíku: vrstvy `approval`, `target`, `artifact`, `code`, `policy`, `triggers`, `acceptance`, `restore` se stavem `pass`, `fail`, `not_proven` a kódem.

Nástroj neumí: nasadit Bota, schválit běh (`--apply`), pozastavit nebo obnovit spouštěče, číst FHIR data, stáhnout ZIP, volat ČSSZ nebo SÚKL. eRecept je mimo rozsah v0.1.

## Předpoklady

- Python 3.9+ (systémový `python3` na macOS stačí), jen standardní knihovna.
- `git` a checkout `dokturek-medplum` s remote `github.com/Dokturek-ai/dokturek-medplum`, na commitu z konfigurace, s čistým stromem a `pnpm install --frozen-lockfile` (Node `^22.18.0 || >=24.2.0`, pnpm 10.28.2 podle `package.json` toho repa).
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
| `RUN_UNAPPROVED` | Běh není v registru na připnutém commitu | Ověř `run_id`. Nový běh musí projít schválením v dokturek-medplum. |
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
3. D-03: zápis jednotlivého Bota bere politiku a spouštěče z cest. Neměnnost připravené sady vynucuje jen runbook.
