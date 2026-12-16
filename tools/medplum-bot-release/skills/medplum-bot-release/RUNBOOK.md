# Runbook operátora: vydání sdílených Medplum Botů

Pro operátora vydání. Agent s pluginem `medplum-bot-release` připraví podklady a ověří je, zápis dělá
operátor. Postup používá stávající CLI z `dokturek-medplum` a nic z něj nekopíruje. Platí pro izolovaný
lokální Medplum a pro sdílený test `https://medplum.test.dokturek.ai`. Produkce je mimo rozsah.

Platí pro každou schválenou sadu. Co se pozastavuje a obnovuje, určuje plán (`invocation` u každého Bota):
Boti se `subscription` nebo `cron` mají spouštěče, Boti jen s `execute` je nemají a kroky 3 a 7 se jich netýkají.

Stavy: `PLAN → READY_FOR_OPERATOR → PAUSED → INSTALLED → VERIFIED → RESTORED`, jinak `HOLD`. Sada jen s `execute`
přeskakuje `PAUSED` a `RESTORED`.
Agent smí doporučit jen `PLAN`, `READY_FOR_OPERATOR` nebo `HOLD`.

## 0. Než začneš

- Sdílený test jen se schváleným oknem, pověřeným operátorem a odpověďmi na otevřené body ze SKILL.md.
  Chybí-li některá odpověď, zůstává sdílený zápis v `HOLD`.
- Checkout `dokturek-medplum` na commitu, který máš v konfiguraci MCP (`medplum_tool_commit`), čistý strom,
  `pnpm install --frozen-lockfile`.
- Nic z tohoto runbooku nekontaktuje ČSSZ ani SÚKL. Syntetické podání je samostatný krok se samostatným souhlasem.

## 1. Původní ZIP (bez Medplumu)

Stáhni přesně schválený artefakt, ne `gh run download` a ne znovu zabalený ZIP. `$ARTIFACT_NAME` je artefakt
workflow sady podle `CANDIDATES` v `seed/eneschopenka/approve-bot-release.ts` (dnes `eneschopenka-bots-candidate`,
`erecept-bots-candidate`, `dekurz-storno-bot-candidate`):

```bash
gh api "repos/Dokturek-ai/dokturek-medplum/actions/runs/$RUN_ID/artifacts?per_page=100" \
  --jq '.artifacts[] | select(.name=="'"$ARTIFACT_NAME"'") | "\(.id) \(.expired) \(.digest)"'
gh api "repos/Dokturek-ai/dokturek-medplum/actions/artifacts/$ARTIFACT_ID/zip" > "$ARTIFACT_DIR/$RUN_ID.zip"
chmod 0400 "$ARTIFACT_DIR/$RUN_ID.zip"
```

Musí existovat právě jeden neexpirovaný artefakt. Jinak skonči. ZIP po stažení neměň: všechny další
kroky čtou tytéž bajty. Pak nech agenta zavolat `release_plan`.

## 2. Plán (bez zápisu)

`release_plan` volá tyto dva příkazy s pevným `MEDPLUM_BASE_URL` a bez přístupových údajů:

```bash
pnpm -s approve:bot-release -- --verify-zip "$ZIP" --run "$RUN_ID" --target https://medplum.test.dokturek.ai
MEDPLUM_BASE_URL=https://medplum.test.dokturek.ai pnpm -s deploy:shared-bot -- --plan-approved-medplum "$ZIP" --run "$RUN_ID"
```

Nikdy nenech `MEDPLUM_BASE_URL` prázdnou: CLI má výchozí hodnotu na localhost.

## 3. Pozastavení (`READY_FOR_OPERATOR → PAUSED`)

Jen pro Boty, které mají v plánu `subscription` nebo `cron`. Sada jen s `execute` místo toho zapíše, kdo smí Bota
volat (politika Bota a role, které ho najdou podle identifikátoru sdíleného Bota, viz `withSharedBotIdentifier` v dokturek-medplum),
a pokračuje krokem 4.

Zapiš si snapshot před změnou, jinak nepokračuj:

1. Seznam všech dotčených ordinací a projekt `dokturek-bots`.
2. Původní hodnoty každé Subscription a každého Cron (aktivní ano/ne), v každé ordinaci zvlášť.
3. Stav fronty: žádné rozpracované úlohy. Vypnutý spouštěč neznamená prázdnou frontu. Neprázdná fronta je `HOLD`.
4. Že během okna nic nespustí auto-link ani jiný deploy (zámek okna).
5. Návrat: schválený předchozí `run_id`, jeho původní ZIP v `ARTIFACT_DIR` a doložená kompatibilita politik.
   Bez návratu se vydání na sdílený test nespouští, nebo předem písemně platí `HOLD` bez návratu.

## 4. Výměna (`PAUSED → INSTALLED`)

Spouští ji operátor, ne agent. Jeden Bot na volání, argumenty z výstupu plánu a ze ZIPu z kroku 1,
pořadí podle plánu. Bot s `--cron` nebo `--subscription` dostane soubor ze stejného ZIPu.

```bash
pnpm -s deploy:shared-bot -- --name <bot> --code <bot>.js --policy <bot>-access-policy.json \
  --audit-event-trigger <podle plánu> --audit-event-destination <podle plánu> \
  [--subscription <šablona ze ZIPu>] [--cron <šablona ze ZIPu>] [--set-secret <jméno z plánu>]
```

Hodnotu tajemství nastav v prostředí příkazu, ne v argumentu. Do záznamů a chatu patří jen jeho jméno.

Po každé chybě nebo nejasné odpovědi stop. Nespouštěj zápis znovu naslepo: nejdřív krok 5.

**Známá mezera (D-03):** CLI pro jednotlivý Bot ověří otisk kódu proti schválení, ale politiku a spouštěče bere
z cest v argumentech. Ověření celého ZIPu v kroku 2 to samo nevynutí. Proto rozbal ZIP z kroku 1 jen jednou do
složky jen pro čtení a ber soubory odtud. Na sdíleném testu je výměna do vyřešení této mezery v `HOLD`
(viz README, Blokátory).

## 5. Zpětné čtení (`INSTALLED → VERIFIED`)

```bash
MEDPLUM_BASE_URL=<cíl> pnpm -s deploy:shared-bot -- --verify-approved-medplum "$ZIP" --run "$RUN_ID" > readback.json
```

Výsledek ulož jako záznam pro agenta do `EVIDENCE_DIR/<run_id>.<profil>.readback.json`:

```json
{
  "record_version": "0.1",
  "profile": "shared-test",
  "run_id": "<run_id>",
  "target": "https://medplum.test.dokturek.ai",
  "observed_at": "<čas čtení v UTC, např. 2026-12-14T00:17:00Z>",
  "tool_commit": "<commit dokturek-medplum, ze kterého CLI běželo>",
  "readback": <obsah readback.json>
}
```

Pro `local-synthetic` je `target` loopback (`http://127.0.0.1:<port>`). Do záznamu nic nepřidávej:
agent záznam s jiným tvarem odmítne. Readback dokládá projekt, všechny Boty sady, runtime, audit a SHA-256 skutečných
bajtů. Nedokládá účinné politiky, spouštěče v ordinacích ani přejímku. Ty ověř zvlášť:
politiky všech Botů sady proti ZIPu (bez `id` a `meta`), spouštěče v každé ordinaci (jen sada se spouštěči),
přístup běžného uživatele. U Bota jen s `execute` patří do přejímky kouřové `$execute` se syntetickým vstupem na
lokálním Medplumu a ověření, že ho najde a smí volat jen role podle jeho politiky.

## 6. Přerušení uprostřed výměny

Příznaky: chyba nebo timeout u některého Bota, readback nové sady selže, agent hlásí `MIXED_RELEASE`.

1. Spouštěče nech vypnuté. Nic nezapínej.
2. Přečti stav: readback nové sady (`run_id` nového vydání) a readback návratové sady (předchozí `run_id`).
3. Pokud nová sada sedí celá, pokračuj krokem 5.
4. Pokud sedí celá návratová sada a politiky odpovídají jejímu ZIPu, stav je `INSTALLED` pro návrat; pokračuj krokem 7 jen s jejím záznamem.
5. Jinak `HOLD`. Návrat výměnou zpět jen na přesný schválený build z jeho původního ZIPu, Bot po Botu, s readbackem po dokončení.
   Pokud původní ZIP nemáš nebo vznikla nekompatibilní data, zůstává `HOLD` a rozhoduje vlastník vydání.

Logiku výměny a návratu nad izolovaným driverem pokrývá v dokturek-medplum `seed/eneschopenka/code-only-swap.ts`
a laboratoř `eneschopenka-swap-lab.yml` nad jednorázovým Medplumem 5.2.15 (zatím jen pro sadu eNeschopenky).

## 7. Obnova (`VERIFIED → RESTORED`)

Jen pro sadu se spouštěči. Obnov jen spouštěče, které byly aktivní ve snapshotu z kroku 3, a jen v ordinacích ze snapshotu. Nikdy nezapínej
vše podle seznamu v repozitáři. Po obnově přečti stav a porovnej se snapshotem. Rozdíl = `HOLD`.
Přejímku běžného lékaře na syntetických datech a jakýkoli test proti státní službě spusť jen se samostatným souhlasem.

## 8. Záznam

Výsledek zapiš do existující evidence (dokturek-docs U4), ne do nového registru: datum UTC, operátor, cíl, projekt,
verze serveru, `tool_commit`, `run_id`, commit kandidáta, `zip_sha256`, všechny Boty sady s očekávaným a pozorovaným otiskem,
výsledek politik a spouštěčů, obnova, výjimky. Bez přístupových údajů, podepsaných URL a dat pacientů.
