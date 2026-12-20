# ARBA fork (Fragile Media) - pokyny pro agenty

Fork open-source nástroje ARBA (AdRank Booster) od Google Marketing Solutions (remote `upstream`,
`google-marketing-solutions/arba`). Fragile Media ho použila pro interní testovací nasazení do Cloud Run
(fáze 1, bez kroků s AI). **Repozitář je veřejný** jako fork veřejného projektu: všechno, co se sem commitne
a pushne, včetně jména a e-mailu autora commitu, je veřejné.

Stav: stav forku a jeho větví vede tento soubor `AGENTS.md` (k 20. 12. 2026). Stav nasazení a provozní
dokumentaci vede soukromý repozitář `fragilemedia/abra`, ne tento fork.

## Větve

- `main` je kopie upstreamu bez úprav. Podle lokálních refů (fetch 20. 12. 2026) zaostává za `upstream/main`
  o 14 commitů. Synchronizace je rozhodnutí vlastníka.
- `fragile-phase1` je nasazovaná varianta: 3 commity nad `main`, mění jen `.gitignore`, `Dockerfile`,
  `common.sh`, `deploy.sh` a `run-docker.sh`. Úpravy forku patří sem, ne na `main`.

## Čím se větev `fragile-phase1` liší od upstreamové dokumentace

`README.md` a `docs/` jsou upstreamové a popisují výchozí hodnoty `main`. Na větvi `fragile-phase1` platí podle kódu:

- `common.sh`: region `LOCATION=europe-west1`, dataset `DATASET=arba_test` (dokumentace uvádí `arba`),
  Cloud Run job `APP_NAME=arba-test` (dokumentace uvádí `arba`). Plánovač se jmenuje `${APP_NAME}-scheduler`,
  tedy `arba-test-scheduler` (dokumentace uvádí `arba-scheduler`). Cesta v bucketu je `gs://<projekt>/arba-test`.
- `deploy.sh`: bucket se zakládá s `--location=$LOCATION`, `--set-env-vars` používá oddělovač `^@^`
  (kvůli seznamu účtů oddělenému čárkami v `ACCOUNT`) a nastavuje `TAGGING_ENABLED=0`.
  Plán v `deploy.sh` zůstal upstreamový (`0 0 * * *` UTC); skutečný plán nasazení vede soukromý runbook.
- `run-docker.sh` (vstupní bod kontejneru): bez `TAGGING_ENABLED` platí 0 a kroky s Gemini (hodnocení
  vstupních stránek, značkování USP/CTA) se spustí jen při `TAGGING_ENABLED=1`.
- `run.sh` (lokální běh) opravu nemá: jakákoli neprázdná hodnota `TAGGING_ENABLED` dál znamená 1.
- `Dockerfile`: základní image `ghcr.io/google/garf` připnutý na digest místo `:latest`.
- `.gitignore`: přidané `google-ads.yaml` a `google-ads*.yaml`.

## Mapa repa

- `README.md`, `docs/`, `mkdocs.yml`: upstreamová dokumentace (instalace, dashboard).
- `deploy.sh`, `upgrade.sh`, `uninstall.sh`, `common.sh`: nasazení, aktualizace a odinstalace v Google Cloud.
- `run.sh`, `run-docker.sh`, `Dockerfile`: lokální běh a běh v kontejneru.
- `workflow-config.yaml`, `sqlite-workflow.yaml`, `queries/`: workflow a dotazy pro garf (Google Ads API, BigQuery).
- `scripts/`: založení dashboardu v Looker Studiu a hodnocení vstupních stránek.
- `.github/workflows/`: upstreamové workflow (publikace dokumentace při push do `main`, publikace image ručně).
- `docs_runbook/` existuje jen lokálně: klon soukromého repozitáře `fragilemedia/abra`, vyloučený přes
  `.git/info/exclude`. Do forku nepatří, nikdy ho nepřidávej ani z něj nic nekopíruj.

## Účet a přístupy

- GitHub firemní účet (`git config --local github.ucet` = `firemni`), organizace `fragilemedia`.
- `google-ads.yaml` s přístupem k Google Ads API do gitu nikdy (hlídá `.gitignore`).
- Přístupové údaje patří do Secret Manageru firemního GCP projektu. Konkrétní projekt, názvy zdrojů a účty
  jsou jen v soukromém runbooku, sem je nepiš.

## Jak spustit a ověřit

- Nasazení: `./deploy.sh`, aktualizace image: `./upgrade.sh`, odinstalace: `./uninstall.sh`. Skripty jsou
  interaktivní a mění skutečné cloudové zdroje: spouštět jen s výslovným souhlasem vlastníka a v pojmenované
  gcloud konfiguraci (`CLOUDSDK_ACTIVE_CONFIG_NAME`), nikdy v konfiguraci `default`.
- Lokální běh: `docs/installation/local.md` a `run.sh`.
- Testy repo nemá. `.pre-commit-config.yaml` definuje upstreamové pre-commit hooky.
- Jestli nasazení běží a jestli data dorážejí, ověřuje soukromý runbook, ne tento repozitář.

## Pravidla pro agenta

- Do tohoto repa nikdy: názvy klientů, ID účtů Google Ads, ID a čísla GCP projektů, e-maily, útraty,
  klíčová slova ani jiné výstupy z BigQuery nebo z dashboardu. Před každým commitem projdi diff s tímto pohledem.
- Upstreamové `README.md` a `docs/` neměň (konflikty při synchronizaci z upstreamu). Odchylky forku popisuj jen tady.
- Commit a push po ucelené části práce, jen na `fragile-phase1`. Pull request do upstreamu jen na pokyn vlastníka.
- Mazání cloudových zdrojů a změny nasazení jen s potvrzením vlastníka.
- Doporučení z dashboardu jsou pro klienta jen pracovní podklad: před sdílením je musí ověřit PPC specialista.
- Osobní údaje (GDPR) sem nepatří ani v testovacích datech.
- Dokumentace Fragile česky, s diakritikou, bez dlouhých a krátkých pomlček (jen `-`).

## Otevřené body (k 20. 12. 2026)

- Jestli nasazení z větve `fragile-phase1` ještě běží: neověřeno k 20. 12. 2026 (vede soukromý runbook).
- `run.sh` nemá opravu `TAGGING_ENABLED` (oprava kódu, ne dokumentace).
- Nastavení forku na GitHubu (Actions, Pages, Dependabot): neověřeno k 20. 12. 2026. Workflow
  `publish-mkdocs.yml` se spouští při push do `main` s právem zápisu.
- Lokální klon `docs_runbook/` by měl ležet mimo fork; přesun je rozhodnutí vlastníka.
