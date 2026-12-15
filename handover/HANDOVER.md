# HANDOVER — KODE15AS (profil + startside)

Levende spesifikasjon (norm «handover» — fasit i
`~/dev/raven-platform/README.md`, seksjon «RAVEN-normer»). Oppdateres i
samme endring som leveranser; punkter krysses av etter hvert. Chat 0
starter med «les handover».

## Hva denne drengen er

`KODE15AS/KODE15AS` er GitHubs profil-repo for kontoen (README-en vises på
https://github.com/KODE15AS), drengen for KODE15s offentlige startside,
**og organisasjonens toppnivå** (norm «organisasjon», fra 2026-11-03):
her bor `organisasjonsplan.md` og eierens egen aktør (toppnivå-hugr,
planlagt). Fortellingen: en AI-first bedrift der hver tjeneste er en
drengr (ett repo, én container, én agent), alle er aktører med
opptjente mandater, og ingenting har skjedd uten en commit.

- `README.md` — profilsiden på GitHub (ferdig førsteutgave, 2026-10-12).
- `drengr.jpg` — DRENGR-illustrasjonen.
- `web/` — startsiden, live på https://kode15.app (dummy; endelig
  utforming pågår).

## Status

- [x] Repo opprettet og klonet til `~/dev/KODE15AS` på raven
      (`git@github-kode15`), 2026-10-12.
- [x] Profil-README med drengr-fortellingen, 2026-10-12.
- [x] Utkast til startside i `web/` (KODE15-webprofil), 2026-10-12.
- [x] Handover-katalog og `.gitignore` på plass, 2026-10-14.
- [x] Container-scaffold (norm «container»): `Dockerfile` (caddy:2-alpine,
      file-server) + `docker-compose.yml` som server `web/` statisk på
      port **8101** (8100 viste seg opptatt av studio15-light-caddyen [repoet: Slettet 15 des 2026 v Jørn]);
      bundet 127.0.0.1 + Tailscale, medlem av `drengr-nett`. 2026-10-14.
- [x] URL via `web-gateway`: **https://kode15as.kode15.app** etter
      drengr-URL-regelen (A-post i deploi-dns + Caddy-blokk), 2026-10-14.
      Etter rot-cutoveren samme dag omdirigerer navnet permanent til
      https://kode15.app (som www).
- [x] Startside-design fase 1 levert 2026-10-14 etter Jørns beslutning
      om forenkling (se «Kjente forhold»): Sone 1 (fortelling +
      drengr-illustrasjon) + Sone 2 «Idégrunnlag» (omskrevet
      GitOps-tekst med punchlinen «Hvis det ikke finnes en commit, har
      det ikke skjedd») + «Se det live»-ruter. Mobilvennlig, kun
      k15-tokens. Videre design itereres ved behov.
- [x] Rot-cutover: utført av web-gateway-drengen 2026-10-14 etter
      bestillingen (kode15.app-roten → kode15as:8101; katalogen flyttet
      til https://web-gateway.kode15.app, verifisert). 01-ruta
      «Driftsstatus» i `web/index.html` oppdatert til katalogens nye URL.
- [x] Driftsstatus: avgjort av Jørn 2026-10-14 — startsiden kun
      *lenker* til web-gateways katalog (01-ruta); ingen innlemming av
      innhold fra andre drengir før de er stabile.
- [x] Lesemodus-lenken fortigate.kode15.app (README): fortigate-drengen
      og web-gateway er i drift, lenken er live — avhengigheten innfridd
      2026-10-14 (andre drengers leveranse).
- [x] DRENGR-menyen utvidet med kodelader 2026-11-06 (Jørns bestilling i
      kodelader-chatten). Samme dag, etter at web-gateway la kjeden:
      lenken byttet fra Funnel-URL-en til https://kodelader.kode15.app
      (kodelader-drengens cutover).
- [x] `web/wifi/` — forklaringen til wifi-målingen, på
      https://kode15.app/wifi/ og lenket fra DRENGR-menyen. Laget av
      WifiOmada-chatten 09.–11.11.2026 (Jørns bestilling der) og live
      siden da, men først committet her 15.12.2026. Mappen er en kopi av
      `~/dev/WifiOmada/signal/www/`, som er kilden: samme `index.html`
      serveres av `wifiomada-signal` på `http://10.10.0.33:8473/`, der
      målingen virker. Her finner den ikke målingen og viser forklaringen
      med knapp videre. Endres siden i WifiOmada, kopieres filene hit og
      containeren bygges på nytt. `web/kode15.css` fikk samtidig de tre
      signalfargene (`--k15-signal-*`) fra webprofilen.
- [x] DRENGR-menyen utvidet med deploi-dns og kontakter 15.12.2026
      (Jørns bestilling i rutr-gateway-chatten).
- [x] Wifi-siden har eget navn fra 15.12.2026 (Jørn):
      https://wifi.kode15.app. rutr-gateway sender navnet til `web/wifi/`
      i denne containeren, og `kode15.app/wifi/` omdirigerer dit. Lenken i
      DRENGR-menyen peker på det nye navnet. Siden har gaffel i
      brødsmulene (kode15.no og kode15.app). `web/wifi/` er fortsatt en
      kopi av `~/dev/WifiOmada/signal/www/`.

## Kjente forhold

- **Låst 2026-11-03 (kveld):** aktør- og mandatmodellen
  (`organisasjonsplan.md`, «Aktører, mandater og beslutninger»).
  «Mennesket har siste ordet — alltid» er fjernet fra README og
  startside — det var forfattet av agent, ikke eier, og var hverken sant
  eller ønsket. Idégrunnlaget er nå de tre grunnsteinene: commit,
  likestilte aktører, opptjente mandater. Normene «organisasjon» og
  «bestilling» i raven-platform oppdatert i samme beslutning.

- **Designbeslutning 2026-10-14 (Jørn), etter kritisk gjennomgang av
  designdokumentet «2026 10 14 Web design start for startsiden»:**
  startsiden forenkles til Sone 1 (fortelling) + Sone 2 (idégrunnlag).
  Sone 3 (parametrisk Cadify-demo) og Sone 4 (statusfaner/PR-er fra
  kjerne-repoer) **utgår** og vurderes helt på nytt når de relevante
  drengene finnes og er stabile. Ingen kopiering av innhold fra andre
  drengir inn på startsiden før de er stabile — lenker er greit.

- README-en er offentlig og leses som profilside — hold den fortellende;
  interne detaljer (porter, stier) bor her i handoveren, ikke der.
- Secrets: ingen i dag; kommer noen, gjelder norm «kontoer» (Bitwarden +
  `.env`, aldri git).
- All git mot KODE15AS skjer fra raven med `git@github-kode15`; commits
  rett på `main` (norm «tbd»).

## Referanser

- Normer: `~/dev/raven-platform/README.md` («RAVEN-normer»).
- Webprofil: `~/dev/raven-platform/webprofil-kode15/`.
- Container-forbilde: `~/dev/fortigate` (scaffold) og `~/dev/deploi-dns`
  (full flyt).
