# RISK — medplum-mcp

## Shrnutí

Riziko: **vysoké**. Agent čte i zapisuje do Medplumu v rozsahu tvého účtu, včetně mazání. Odpovědi z Medplumu se stávají součástí konverzace a odcházejí k poskytovateli modelu.

## Přístup k datům

- Prostředí: Medplum dev-pre-production, `https://medplum.test.dokturek.ai`.
- Rozsah: všechny FHIR zdroje, které vidí tvůj účet. Určuje ho tvoje `ProjectMembership` a `AccessPolicy`. Token nenese SMART scopes, takže ho Medplum nad rámec účtu dál neomezuje.
- Operace: `GET`, `POST`, `PUT`, `PATCH`, `DELETE` přes `fhir-request`, včetně batch a transaction Bundle na base URL.
- Data mimo Medplum: obsah odpovědí jde k poskytovateli modelu — u Claude k Anthropicu, u Codexu k OpenAI. V testovacím prostředí smí být jen syntetická data.

## Co se může pokazit

- Smazání nebo přepsání dat (`DELETE`, `PUT`), i hromadně jedním batch nebo transaction Bundle.
- Prompt injection: text uložený ve FHIR zdroji (poznámka, popis) může agenta navést k operaci, kterou jsi nezadal.
- Únik dat do kontextu modelu, i při čistém čtení.
- Únik tokenu z lokálního úložiště (`~/.mcp-auth/`, úložiště Claude Code nebo Codexu). Access token platí 1 hodinu. Konfigurace nástroje (Claude Code, most pro Claude Desktop, Codex) žádají jen scope `openid profile` bez `offline_access`, tedy bez refresh tokenu (viz Známé omezení v README). Starší konfigurace ho žádala; refresh token z ní může zůstat v `~/.mcp-auth/`. Diagnostika `mcp-smoke` `offline_access` žádá a refresh token ukládá do systémového úložiště, viz její [RISK.md](../mcp-smoke/RISK.md).
- Konfigurace upravená tak, že míří na jiné prostředí.

## Ochrany

| Ochrana | Kde platí |
|---|---|
| Osobní OAuth přihlášení: authorization code + PKCE (S256), veřejní klienti bez secretu, přesná shoda redirect URI | všichni klienti |
| Hook `hooks/confirm-writes.sh` hlídá všechny MCP nástroje se jménem obsahujícím medplum (plugin, ruční server i synchronizovaný konektor): každý zápis přes `fhir-request`, čtení správy projektu, identit a Botů (`Project`, `ProjectMembership`, `ClientApplication`, `User`, `Login`, `Bot`, `admin`, `auth`, `oauth2`) a každá `$operace` mimo čtecí (`$expand`, `$lookup`, `$validate-code`, `$translate`, `$subsumes`, `$everything`, `$meta`) vyžaduje tvoje potvrzení. Cestu s absolutní URL, `..`, `%`, řídicím nebo bílým znakem, `#` nebo zpětným lomítkem zamítne (URL parser takové znaky maže a schoval by únik). Nástroje `search` a `fetch` pustí jen na serverech toolkitu, z dokumentačního serveru jen známé čtecí nástroje. Neznámý nástroj Medplum MCP vyžaduje potvrzení. Výstup Pythonu, který není jediné rozhodnutí hooku, vede také k potvrzení. Když hook nepřečte vstup, `python3` chybí, nespustí se nebo skončí chybou, ptá se taky. | jen Claude Code plugin |
| Medplum odmítne `path`, která míří na **jiný** origin — ochrana proti úniku tokenu na cizí server (Medplum ≥ 5.2.0). Únik z `/fhir/R4/` v rámci stejného originu verze před 5.2.18 neblokují; kontrolu cesty přidal Medplum 5.2.18, na testovacím serveru ji zatím neověřil smoke test (viz níže). | server |
| `mcp-remote` připnutý na 0.14.3 | most pro Claude Desktop |
| Allowlist hostitelů, kontrola připnutých verzí a vzorů secrets v CI (`scripts/check_repo.py`, gitleaks) | repo |
| Instalátor při konfliktu nevypisuje existující konfiguraci se secrets a náhradu vyžaduje povolit přes `--force` | instalátor Claude Desktopu, regresní test |
| Instalátor odmítne neplatnou konfiguraci bez výpisu obsahu, zapisuje konfiguraci i zálohu s oprávněním `0600` a symlink zachová zápisem do jeho cíle | instalátor Claude Desktopu, regresní testy |

## Co ochrany nepokrývají

- Claude Desktop a Codex hook nemají. Zápisy, citlivá čtení i únik z `/fhir/R4/` hlídáš jen schvalováním v klientovi.
- **Únik z `/fhir/R4/` v rámci stejného originu:** audit z 16. 11. 2026 doložil, že `fhir-request` vrátil `/healthcheck` pro absolutní URL, `../../healthcheck` i `%2e%2e/%2e%2e/healthcheck` ([dokturek-docs, audit 47/10](https://github.com/Dokturek-ai/dokturek-docs/blob/main/zdroje/audity/47-audit-healthcare-2026-11-16/10-mcp-oprava-a-overeni.md)). Hook tyto cesty v Claude Code zamítne. Upstream oprava je ve vydaném Medplumu 5.2.18 ([medplum/medplum#11410](https://github.com/medplum/medplum/pull/11410), vydáno 20. 11. 2026). Testovací server podle [runbooku `dokturek-medplum`](https://github.com/Dokturek-ai/dokturek-medplum/blob/main/deploy/coolify/README.md) hlásil 13. 12. 2026 verzi 5.2.18, opravu by tedy měl mít; proti němu to zatím nikdo neověřil. Dokud to neověří smoke test, počítej s tím, že bez hooku jsou správa projektu a auth cesty dostupné i čtením.
- **Účet určuje rozsah.** Medplum zatím nemá schválené klinické AccessPolicy, takže token člověka s rolí správce projektu má téměř plná práva v projektu. Nepřipojuj se účtem super-admina ani správce projektu; pro agenta používej účet s co nejužším členstvím. Čtecí OAuth klient a AccessPolicy pro agenty jsou otevřené rozhodnutí vlastníka.
- **Test a produkce nejsou oddělené čistě.** [Mapa prostředí](https://github.com/Dokturek-ai/dokturek-docs/blob/main/wiki/provoz/prostredi.md) k 15. 11. 2026 zaznamenává produkční frontend (Coolify `production`) proti testovacímu Medplumu; dnešní zapojení produkčního prostředí uvádí jako nezjištěné. Slib „jen syntetická data“ proto platí, jen dokud do testovacího Medplumu nikdo nezadá skutečná data. Klasifikaci dat v `medplum.test` musí potvrdit vlastník.
- **Timeout hooku:** když hook nedoběhne do 20 s (např. pomalý první start Pythonu), Claude Code bere timeout jako neblokující chybu a volání pustí. Pokud hook často trvá dlouho, nástroj nepoužívej a nahlas to vlastníkovi.
- **Serverová oprava cesty:** od vydané verze 5.2.18 kontroluje Medplum výslednou cestu `fhir-request` sám ([#11410](https://github.com/medplum/medplum/pull/11410)). Testovací server na 5.2.18 přešel, chování opravy na něm ale není ověřené, proto se v Claude Code dál spoléhej na hook. Hook má smysl i s opravou: serverová kontrola cesty neřeší citlivá čtení (`Project`, `ClientApplication`, `Bot` …) uvnitř `/fhir/R4/`.
- **Vynesení dat jinými nástroji:** text ve FHIR datech může agenta navést, aby přečtená data poslal ven přes WebFetch nebo `curl`. Když jsi připojený k Medplumu, nepovoluj trvale WebFetch ani síťové příkazy v shellu.
- **Podmínky poskytovatele modelu:** spotřebitelské plány mohou data použít k trénování. Používej organizační nebo API účet.
- Hook se zeptá, ale operaci neposoudí. Co potvrdíš, to se provede.
- Čtení (`GET`) hook nepotvrzuje — data jdou do kontextu modelu podle tvého nastavení oprávnění v klientovi.
- Read-only režim nástroj záměrně nemá. Oprávnění určuje tvůj Medplum účet.
- Ochrana tokenu na disku závisí na zabezpečení tvého stroje.

## Vypnutí a odvolání přístupu

Na tvém stroji: odhlášení podle [README](README.md#odhlášení-a-odebrání).

Na serveru — správce Medplumu v Coolify, resource `medplum` (projekt `dokturek-EHR`):

- Vypnout MCP pro všechny: `MEDPLUM_MCP_ENABLED=false` a redeploy. Server pak endpoint `/mcp` nepřipojí.
- Zablokovat jednoho klienta: odebrat ho z `MEDPLUM_DEFAULT_OAUTH_CLIENTS` a redeploy. Nová přihlášení přes něj selžou, už vydané access tokeny platí do vypršení (1 hodina). Klient `dokturek-claude-code-dev` sdílí Claude Code, most pro Claude Desktop i diagnostika `mcp-smoke`; jeho zablokování vypne všechny tři.
- Odvolat relace konkrétního uživatele: zneplatnit jeho `Login` zdroje v Medplumu.

## Vlastník a revize

- Vlastník: Petr Sovadina (@petrsovadina)
- Výchozí revize: 2026-10-24 — Medplum 5.2.1, mcp-remote 0.14.3, Claude Code 2.1.310, Codex CLI 0.163.0. Scope bez `offline_access` kvůli chybě refresh flow v Medplumu.
- Revize hooku: 2026-11-22 — verze 0.2.0: matcher na všechny nástroje Medplum MCP, zamítnutí úniku z `/fhir/R4/`, potvrzení citlivých čtení a neznámých nástrojů, fail closed i při nefunkčním `python3`; regresní testy. Server hlásí Medplum 5.2.15, úplná revize proti této verzi zbývá.
- Revize instalátoru: 2026-11-01 — verze 0.1.1 odstraňuje výpis existující konfigurace při konfliktu; testy používají pouze syntetická data a dočasný soubor.
- Revize instalátoru a smoke testu: 2026-11-23 — verze 0.2.0: instalátor odmítá neplatnou konfiguraci, zachová symlink a zapisuje s `0600`; `smoke_test.py --e2e` maže log mostu po úspěchu a sonda DCR je popsaná jako jediný záměrný `POST` mimo MCP; upřesněné tvrzení o refresh tokenu; ověřeno `claude plugin validate --strict` na 2.1.330.
- Revize dokumentace: 2026-12-16 — verze 0.2.2, jen text, bez změny konfigurace a chování. Únik z `/fhir/R4/` přes `fhir-request` je upstream opravený ve vydaném Medplumu 5.2.18 ([#11410](https://github.com/medplum/medplum/pull/11410), 20. 11. 2026), ne jen na `main`. Chyba `Invalid client` při obnově tokenu výchozích OAuth klientů je upstream opravená v 5.2.20 ([#11770](https://github.com/medplum/medplum/pull/11770), 14. 12. 2026). Testovací server podle dokumentace repa dál běží na 5.2.15, takže hook zůstává do upgradu jedinou kontrolou cesty a scope zůstává bez `offline_access`. K dispozici je `mcp-remote` 0.18.3; pin zůstává 0.14.3, dokud proti nové verzi neprojde `smoke_test.py --e2e`. Pro 0.14.3 není známá bezpečnostní advisory (jediná, CVE-2025-6514, se týká verzí < 0.1.16). Zdroj: [GitHub Releases medplum/medplum](https://github.com/medplum/medplum/releases), npm registry, čteno 16. 12. 2026.
- Revize dokumentace: 2026-12-21 — verze 0.2.3, jen text, bez změny konfigurace a chování. Od 16. 12. vyšly Medplum 5.2.21, 5.3.0 a 5.3.1 (17. 12. 2026). 5.3.0 připravuje v6: datové migrace v33–v57 jsou povinné před 6.0.0 ([#11876](https://github.com/medplum/medplum/pull/11876)), nové systémové nastavení `legacyAllowNoAccessPolicy` ([#11859](https://github.com/medplum/medplum/pull/11859)), vlastník projektu dostává výchozí Admin access policy ([#11845](https://github.com/medplum/medplum/pull/11845)), `Project.defaultPatientAccessPolicy` se převádí do `defaultAccessPolicies` ([#11846](https://github.com/medplum/medplum/pull/11846)) a `Bot.cronTiming` je deprecated ve prospěch `cronString` ([#11823](https://github.com/medplum/medplum/pull/11823)). Nástroje v tomto repu `cronTiming`, `defaultPatientAccessPolicy` ani `legacyAllowNoAccessPolicy` nepoužívají (grep). Aktuální `mcp-remote` je 0.19.0 (17. 12. 2026); pin zůstává 0.14.3 ze stejného důvodu jako výše. Zdroj: [Medplum 5.3.0](https://github.com/medplum/medplum/releases/tag/v5.3.0), [release notes 5.2.18](https://github.com/medplum/medplum/releases/tag/v5.2.18), npm registry, čteno 21. 12. 2026.
- Revize dokumentace: 2026-12-21 — verze 0.2.4, jen text, bez změny konfigurace a chování. Odkazy na audit a mapu prostředí vedou do nové struktury `dokturek-docs` (`zdroje/`, `wiki/`; revize `7e965d4`). Tvrzení o produkčním frontendu má datum záznamu, protože mapa jeho dnešní zapojení nepotvrzuje. `scripts/check_repo.py` nově odmítne odkaz podle staré číslované struktury. Oprava verze serveru: testovací Medplum hlásil 13. 12. 2026 `5.2.18-98c2d22` ([runbooku `dokturek-medplum`](https://github.com/Dokturek-ai/dokturek-medplum/blob/main/deploy/coolify/README.md), revize `81654ee`), starší zápisy v této sekci uvádějí 5.2.15. Oprava obnovy tokenu z 5.2.20 na něm dál chybí, scope proto zůstává bez `offline_access`.
- Revize dokumentace: 2026-12-22 — verze 0.2.5, jen text, bez změny konfigurace a chování. README má na začátku oddíl „Jak nástroj správně použít“.
- Revize nejpozději při upgradu Medplumu, změně OAuth klientů, novém klientovi nebo změně verze `mcp-remote`. Testovací server přešel 9. 11. 2026 na Medplum 5.2.15 a 13. 12. 2026 hlásil 5.2.18; úplná revize proti 5.2.18 zatím neproběhla. Zbývá na něm ověřit smoke testem kontrolu cesty (5.2.18) a dopad breaking změn 5.2.18 (redirect URI při loginu, Boti s `runAsUser`, Redis 7, AccessPolicy). Další upgrade cílí na 5.3.x. Po něm ověř opravu obnovy tokenu (5.2.20) a zvaž návrat `offline_access`. Před ním zkontroluj přípravu v6 z 5.3.0: výchozí Admin access policy vlastníka projektu a `legacyAllowNoAccessPolicy` mohou změnit, co uvidí MCP klient přihlášený jako vlastník.
