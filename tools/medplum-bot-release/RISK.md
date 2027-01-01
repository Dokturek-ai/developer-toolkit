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
- Zápis jednotlivého Bota vezme politiku nebo spouštěč z jiného souboru než ze schváleného ZIPu (D-03). Pro sdílený test uzavřeno, viz „Co ochrany nepokrývají“.
- Operátor omylem nasadí celé starší schválené vydání Bota (D-03a).
- Bot dostane jiný audit, popis nebo tajemství, než určuje plán (D-03b).
- Ze sady se nasadí jen část Botů (D-03c).
- Návrat eReceptu přes běh brány projde bez porovnání souborů (D-03d).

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
| Soubory `--policy`, `--subscription` a `--cron` při zápisu jednotlivého Bota: bajty se před prvním síťovým voláním porovnají s jedním schválením kódu, jinak `bot-release-files-differ` | `deploy:shared-bot` v dokturek-medplum (spec 020), ne tento nástroj |
| Ruční kontroly operátora k D-03a až D-03d | RUNBOOK.md, kroky 0, 4 a 5 |
| Přechody do zápisových stavů a obnova jen operátorem | SKILL.md, RUNBOOK.md |

## Co ochrany nepokrývají

- Kdo může zapisovat do `artifact_dir`, `evidence_dir` nebo do checkoutu, může nástroj oklamat. Složky drž `0700` pod svým účtem. Připnutý commit chrání před nečekanou změnou, ne před vědomě podvrženým lokálním commitem.
- Záznam readbacku je jen tak pravdivý, jak ho operátor uložil. Je to datovaný doklad, ne živé čtení.
- Nástroj neověřuje účinné politiky, spouštěče v ordinacích, stav fronty ani přejímku lékaře.
- Že připnutý checkout obsahuje kontrolu souborů vydání (dokturek-medplum PR #170). Ověřuje to operátor podle runbooku, krok 0.
- D-03a až D-03d níže: kontrola souborů vydání je nezachytí, do opravy je hlídá operátor ručně.
- Anotace `readOnlyHint` jsou pro klienta informativní; chování vynucuje server.
- Od v0.2 nástroj nezná úplnost sady Botů. Že schválení obsahuje všechny Boty své sady, zaručuje `approve:bot-release` v `dokturek-medplum` a review jeho PR. Nástroj ověří, že ZIP a plán CLI odpovídají schválení přesně, ne že je schválení úplné.
- Způsob spuštění, audit a tajemství Botů bere nástroj z plánu CLI na připnutém commitu. Chybu v tomto plánu nástroj nepozná, jen ji přenese.

### D-03: uzavřeno pro sdílený test

Původní znění: zápis jednotlivého Bota bere politiku a spouštěče z cest v argumentech a neměnnost připravené sady vynucuje jen runbook.

Od dokturek-medplum PR #170 (`f06e175a`, [spec 020](https://github.com/Dokturek-ai/dokturek-medplum/blob/main/specs/020-kontrola-vydani-botu/spec.md)) `deploy:shared-bot` před prvním síťovým voláním porovná bajty `--policy`, `--subscription` a `--cron` s otisky jednoho schválení kódu. Při rozdílu, chybějícím nebo přebytečném souboru skončí `bot-release-files-differ`.

Důkaz z 1. 1. 2027 na `main` `b181442a` repozitáře dokturek-medplum, lokálně a bez sítě ([spec 020, „Ověření během 1. 1. 2027“](https://github.com/Dokturek-ai/dokturek-medplum/pull/228)): 97 z 97 testů prošlo a asi 30 pokusů podstrčit jinou politiku nebo spouštěč skončilo odmítnutím před přihlášením. Proti serveru se nic neověřovalo.

Uzavření platí jen pro checkout, jehož připnutý commit obsahuje kontrolu z dokturek-medplum PR #170 (`f06e175a165c3202434ca3ac746d1b26f5ed6248`). Nástroj to nevynucuje: `verify_checkout` kontroluje remote, shodu `HEAD` s `medplum_tool_commit` a čistý strom. Se starším připnutým commitem CLI soubory neporovnává a platí původní D-03 i s `HOLD`; ověření je v runbooku, krok 0.

Rozhodnutí vlastníka (Petr, 1. 1. 2027): „Ano pro test, čtyři zbylé díry sepsat jako nové riziko“. D-03 je tím uzavřená pro výměnu na sdíleném testu `https://medplum.test.dokturek.ai`. Pro produkci rozhodnuto není: schválení pro ni neexistuje a runbook ji nepokrývá.

### D-03a až D-03d: co kontrola souborů nezachytí

Týž běh z 1. 1. 2027 ukázal čtyři věci, které při zápisu projdou. Otázky O-1 a O-2 jsou otevřené otázky spec 020; vlastník o nich nerozhodl.

| Riziko | Co projde | Dopad | Ruční kontrola do opravy | Co ji uzavře |
|---|---|---|---|---|
| D-03a | Celé starší schválené vydání téhož Bota pro cíl. Zápis nezná zamýšlený `run_id`; je to záměr kvůli návratu. | Na testu běží starší kód a politika, než kdo čeká, například Bot bez nové verze kontraktu. | Soubory ber jen z jednou rozbaleného ZIPu zvoleného běhu. Před každým zápisem porovnej `shasum -a 256` souboru `--code` s otiskem Bota v plánu téhož `run_id`. Po výměně zpětné čtení s tímto `run_id`. | Vazba zápisu na `run_id` v `deploy:shared-bot`. Změna v dokturek-medplum, nerozhodnuto. |
| D-03b | Jiné hodnoty `--audit-event-trigger` a `--audit-event-destination` (`never` i `log` projde), libovolný `--description`, `--set-secret` navíc nebo chybějící (O-2). | Běh Bota nezanechá `AuditEvent`. Botovi chybí tajemství nebo zůstane staré. Tajemství navíc čtou všichni sdílení Boti. | Audit a jména tajemství opiš z plánu, nic nepřidávej. Audit po výměně potvrdí zpětné čtení. Jména tajemství v projektu `dokturek-bots` zkontroluj zvlášť; zpětné čtení je neověřuje. | Rozhodnutí vlastníka k O-2 a porovnání těchto hodnot se schválením v dokturek-medplum. |
| D-03c | Neúplná sada. Zápis je po jednom Botu a nic nehlídá, že přišli na řadu všichni. | Smíšená sada: jeden Bot nový, druhý starý. | Odškrtávej Boty podle plánu. Spouštěče nech vypnuté, dokud zpětné čtení neprojde pro celou sadu; `MIXED_RELEASE` je krok 6 runbooku. | Zpětné čtení ji odhalí už dnes. Vynucení při zápisu (celá sada jedním příkazem) nikdo nenavrhl ani nerozhodl. |
| D-03d | Návrat eReceptu kódem schváleným během brány (`ERECEPT_GATEWAY_FALLBACK_RUNS`). Takové schválení nemá seznam souborů, nástroj jen vypíše `WARNING <bot>: files NOT compared with a release` a bez čekání pokračuje zápisem; výsledek pak nese `releaseFiles: not-compared` (O-1). | Pro tuto cestu platí původní D-03: politika a spouštěče z libovolných souborů. | Na sdíleném testu se vracej jen na běh, který ukáže `release_list`; to ověř před zápisem, varování přijde pozdě. Výsledek s `releaseFiles: not-compared` ber jako přerušení podle kroku 6 runbooku. | Rozhodnutí vlastníka k O-1: odstranění záznamů brány, nebo doplnění jejich otisků. |

Týká se jen eReceptu: jiná sada návrat přes běh brány nemá.

## Vypnutí a odvolání přístupu

- Claude Code: `/plugin uninstall medplum-bot-release@dokturek-dev-toolkit` nebo vypnutí serveru v `/mcp`.
- Codex: odebrat blok `[mcp_servers.medplum-bot-release]` z `~/.codex/config.toml`.
- Smazat `~/.config/dokturek/medplum-bot-release.json`: všechny nástroje pak vrací `CONFIG_MISSING`.
- Nástroj nemá serverovou část ani vlastní přístupy, na serveru není co odvolávat.

## Vlastník a revize

- Vlastník: @petrsovadina (CODEOWNERS toolkitu)
- Revize dokumentace: 2027-01-01, verze 0.2.3, jen text, bez změny konfigurace a chování nástroje. D-03 uzavřená pro sdílený test kontrolou ze spec 020 v dokturek-medplum (rozhodnutí vlastníka 1. 1. 2027), nová rizika D-03a až D-03d, ruční kontroly operátora v runbooku včetně ověření, že připnutý checkout obsahuje dokturek-medplum PR #170. Pro produkci rozhodnuto není.
- Předchozí revize dokumentace: 2026-12-27, verze 0.2.2, jen text skillu, bez změny konfigurace a chování. U kódu `CONFIG_MISSING` uvádí umístění konfigurace.
- Starší revize dokumentace: 2026-12-22, verze 0.2.1, jen text, bez změny konfigurace a chování. README má na začátku oddíl „Jak nástroj správně použít“.
- Poslední věcná revize: 2026-12-16, verze 0.2.0 (obecná sada Botů místo osmi Botů eNeschopenky, nástroj `release_list`, způsob spuštění z plánu CLI, `NO_TRIGGERS` pro sadu jen s `$execute`; ochrany zápisu beze změny)
- Předchozí: 2026-12-15, verze 0.1.0 (první verze)
- Revize nejpozději při: zapnutí živého readbacku, změně CLI nebo registru v `dokturek-medplum`, zavedení popisu vydání, prvním vydání na sdílený test.
