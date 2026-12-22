# Opgavestyring

Mathias' personlige opgavestyring. Én fil, `index.html`, uden byggetrin og uden afhængigheder ud over Google Fonts. Al tekst og alle kommentarer er på dansk.

- **Online:** GitHub Pages fra `main` (rod) på https://daugaard92.github.io/Opgavestyring/. `.nojekyll` får Pages til at servere filerne, som de er.
- **Claude-udgave:** samme fil er udgivet som artifact på claude.ai (https://claude.ai/artifact/ABEwdkPkVmxYjcAfbij6MX, capabilities `db`, `user`, `downloads`). Ret `index.html` her og udgiv den samme fil begge steder. Siden skal derfor overholde artifact-reglerne: intet `alert`/`confirm`/`prompt`, `localStorage` i `try/catch`, scripts kun inline (Googles login-script hentes kun uden for Claude).
- **Visninger** (hash-ruter): `#idag`, `#tavle` (At gøre / I gang / Venter), `#liste`, `#kalender`, `#gantt`, `#arkiv`, `#statistik`.
- **Opgave:** `{ id, title, cat, prio 1–3, start 'ÅÅÅÅ-MM-DD', due 'ÅÅÅÅ-MM-DD', est, spent (timer), notes, status todo|doing|wait|done, created, done, updated, subs [{id,t,d}], rec d|wd|w|2w|m|q, who, star, timer (starttid), log [{ts,a}] }`. `KEYS`/`clean()` styrer, hvad der gemmes.
- **Lager:**
  - `localStorage`: `opgaver.v1` (alle opgaver), `opgaver.del` (slettede: id → tid), `opgaver.ui` (filtre).
  - I artifacten: `claude.use('db')` under `data/users/<id>/`, ét dokument pr. opgave.
  - Uden for Claude: Google Drive via `GD`-modulet (Google Identity Services, token-model, scope `drive.appdata`, filen `opgaver.json` = `{ v, app, tasks, del }` i appDataFolder). Fletning pr. opgave efter `updated`; slettede huskes 90 dage. Token i `opgaver.gtok`, fil-id i `opgaver.gfile`. Klient-id'et er det samme som i Bokseprogram (Google-projektet godkender origin `https://daugaard92.github.io`); vil Mathias have sit eget navn på login-skærmen, skal der laves et nyt OAuth-klient-id og skiftes ind i `CLIENT`.
- **Gantt** (`renderGantt`, `gSpan`, `gProg`, container `#g-chart`): en bjælke pr. opgave fra `start` (ellers oprettelsesdagen) til `due` (fuldførte til fuldført-dagen; uden deadline en åben bjælke ud fra estimatet). Zoom dage/uger/måneder (`ui.gz`), gruppering kategori/status/prioritet (`ui.ggrp`), vis fuldførte (`ui.gdone`), filtrene øverst gælder. Træk bjælken = flyt start og deadline, træk i enderne = ret start eller deadline (med Fortryd), klik = åbn opgaven. Overskredne får en stribet hale til i dag. Startdato kan også sættes i skuffen (`#d-start`).
- **Tema:** mørkt som standard (samme blå gradient som den store timer), lyst med knappen `#thm` i toppen. Valget ligger i `localStorage` `opgaver.theme` og sættes af et lille script i `<head>` før siden tegnes (`data-theme` på `<html>`). Mørkt tema er reglerne `:root[data-theme=dark] …` i CSS'en.
- **Stor timer** (`#focus`, `openFocus`/`closeFocus`/`drawFocus`): åbner på hele skærmen, når tidtagning startes (`toggleTimer`), og ved klik på timer-pillen. Viser brugt tid i alt (stort), denne gang, sekundring, estimatet som orange bue, delopgaver, Pause/Fortsæt og Fuldført. Mellemrum = pause/fortsæt, Esc = minimér (tiden kører videre). Fuld skærm-knap (skjult, hvor Fullscreen API ikke er tilladt), skærmlås via Wake Lock, tiden står i fanens titel. Brugt tid gemmes med 4 decimaler.
- **Hurtig indtastning** (`parse()`): `#kategori`, `!høj/!lav`, `i dag/i morgen/fredag/næste uge/20/12/+3`, `2t/30m`, `@person` (status Venter), `hver uge/måned/hverdage/kvartalsvis`, `*` (fokus).
- `privatliv.html` og `vilkaar.html` er de sider, Googles samtykkeskærm linker til.

## Test

Playwright mod `http://localhost:8080` (kør `python3 -m http.server 8080` i mappen). Googles login og Drive-API'et efterlignes med `context.route` (`accounts.google.com/gsi/client` og `googleapis.com/drive|upload`), og to browserkontekster viser, at oprettelse og sletning følger med mellem enheder. Kør også siden fra `file://` for at se, at den virker uden net og uden Claude.
