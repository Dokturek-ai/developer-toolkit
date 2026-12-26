# RISK — medplum-bot-release

## Shrnutí

Riziko: **střední**. Samotný nástroj jen čte lokální soubory a spouští dva offline příkazy, ale jeho výstup ovlivňuje rozhodnutí o vydání klinického kódu na sdílený test. Falešné „v pořádku“ je horší než chyba.

## Přístup k datům

- Prostředí: žádné živé. Živé čtení Medplumu je vypnuté v kódu. Profily `local-synthetic` a `shared-test` určují jen, jaký záznam a cíl nástroj přijme.
- Čte: registr schválení v checkoutu `dokturek-medplum` na připnutém commitu, původní ZIP kandidáta a záznam readbacku ve spravovaných složkách.
- Spouští: `git` (jen čtecí podpříkazy) a `pnpm -s approve:bot-release -- --verify-zip` a `pnpm -s deploy:shared-bot -- --plan-approved-medplum`. Oba jsou offline a nepotřebují přístupové údaje.
- Nezapisuje nikam kromě dočasné kopie ZIPu, kterou hned smaže.
- K poskytovateli modelu odchází: čísla běhů, commity, otisky SHA-256, kódy výsledků a čas záznamu. Žádná klinická data, tokeny, URL s podpisem, cesty na disku ani výstup CLI.

## Co se může pokazit

- Agent nebo člověk vezme `not_proven` jako souhlas a pustí výměnu na sdíleném testu.
- Podvržený ZIP nebo záznam readbacku ve spravované složce.
- Checkout `dokturek-medplum` na jiném commitu nebo s lokálními změnami registru.
- Prompt injection přes obsah registru, ZIPu, záznamu nebo výstupu CLI.
- Operátor po přerušení výměny zapne spouštěče nad smíšenou sadou Botů.
- Zápis jednotlivého Bota vezme politiku nebo spouštěč z jiného souboru než ze schváleného ZIPu (D-03).

## Ochrany

| Ochrana | Kde platí |
|---|---|
| Jen čtyři nástroje, uzavřený vstup `run_id` + `profile` (`release_list` bez vstupu), neznámý nástroj je chyba protokolu | server |
| Žádný zápisový příkaz v kódu, živé čtení vypnuté konstantou, test kontroluje zdroják | server, testy |
| Cíl schválení pevně `https://medplum.test.dokturek.ai` (v allowlistu), `MEDPLUM_BASE_URL` vždy nastavená, bez fallbacku na localhost | server |
| Checkout: očekávaný remote, připnutý commit, čistý strom; registr čtený z připnutého commitu | server |
| Právě jedno schválení pro `run_id`; tvar záznamu: 1 až 32 Botů s bezpečným jménem a SHA-256, každý Bot se svou politikou v zapojení, jména souborů bez cest | server, testy |
| Plán CLI musí obsahovat přesně schválené Boty s jejich otisky; Subscription nebo Cron jen tehdy, když schválené zapojení obsahuje odpovídající šablonu; audit z povoleného výčtu; tajemství jen jako jména proměnných | server, testy |
| ZIP: běžný soubor bez symlinku, limit velikosti, SHA-256 proti registru před CLI, neměnná kopie | server |
| Výstup CLI se jen parsuje a porovnává se schválením; stderr se zahazuje; výstup nástroje jen podle schématu | server, testy |
| Záznam readbacku: přesný tvar, profil, běh, cíl, čas ne v budoucnosti; vždy `historical_record` s `observed_at` | server, testy |
| Politiky, spouštěče, přejímka a obnova vždy `not_proven`; `not_applicable` jen u sady, kde žádný Bot podle plánu nemá Subscription ani Cron | server, testy |
| Přechody do zápisových stavů a obnova jen operátorem | SKILL.md, RUNBOOK.md |

## Co ochrany nepokrývají

- Kdo může zapisovat do `artifact_dir`, `evidence_dir` nebo do checkoutu, může nástroj oklamat. Složky drž `0700` pod svým účtem. Připnutý commit chrání před nečekanou změnou, ne před vědomě podvrženým lokálním commitem.
- Záznam readbacku je jen tak pravdivý, jak ho operátor uložil. Je to datovaný doklad, ne živé čtení.
- Nástroj neověřuje účinné politiky, spouštěče v ordinacích, stav fronty ani přejímku lékaře.
- D-03: neměnnost souborů politik a spouštěčů při ručním zápisu vynucuje jen runbook.
- Anotace `readOnlyHint` jsou pro klienta informativní; chování vynucuje server.
- Od v0.2 nástroj nezná úplnost sady Botů. Že schválení obsahuje všechny Boty své sady, zaručuje `approve:bot-release` v `dokturek-medplum` a review jeho PR. Nástroj ověří, že ZIP a plán CLI odpovídají schválení přesně, ne že je schválení úplné.
- Způsob spuštění, audit a tajemství Botů bere nástroj z plánu CLI na připnutém commitu. Chybu v tomto plánu nástroj nepozná, jen ji přenese.

## Vypnutí a odvolání přístupu

- Claude Code: `/plugin uninstall medplum-bot-release@dokturek-dev-toolkit` nebo vypnutí serveru v `/mcp`.
- Codex: odebrat blok `[mcp_servers.medplum-bot-release]` z `~/.codex/config.toml`.
- Smazat `~/.config/dokturek/medplum-bot-release.json`: všechny nástroje pak vrací `CONFIG_MISSING`.
- Nástroj nemá serverovou část ani vlastní přístupy, na serveru není co odvolávat.

## Vlastník a revize

- Vlastník: @petrsovadina (CODEOWNERS toolkitu)
- Revize dokumentace: 2026-12-27, verze 0.2.2, jen text skillu, bez změny konfigurace a chování. U kódu `CONFIG_MISSING` uvádí umístění konfigurace.
- Předchozí revize dokumentace: 2026-12-22, verze 0.2.1, jen text, bez změny konfigurace a chování. README má na začátku oddíl „Jak nástroj správně použít“.
- Poslední věcná revize: 2026-12-16, verze 0.2.0 (obecná sada Botů místo osmi Botů eNeschopenky, nástroj `release_list`, způsob spuštění z plánu CLI, `NO_TRIGGERS` pro sadu jen s `$execute`; ochrany zápisu beze změny)
- Předchozí: 2026-12-15, verze 0.1.0 (první verze)
- Revize nejpozději při: zapnutí živého readbacku, změně CLI nebo registru v `dokturek-medplum`, zavedení popisu vydání, prvním vydání na sdílený test.
