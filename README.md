# STAT110 · Eksamensøving

Øvingsside for STAT110 Grunnkurs i statistikk (UiB), eksamen 7. desember 2026.
Prøveeksamener, tidligere eksamener og temasett med automatisk retting av flervalg (med minuspoeng som i Inspera), selvretting av langsvar etter poengmal eller AI-retting med Claude, formelark og tabeller, og en studieradar som viser hva du bør øve mer på.

Statisk side uten byggesteg i nettleseren. Den publiseres med GitHub Pages fra `main`.

## Struktur

| Mappe/fil | Innhold |
|---|---|
| `index.html`, `eksamen.html`, `formelark.html`, `manual.html` | Sidene |
| `js/` | `common.js` (markdown, KaTeX, lagring, poeng), `exam.js` (eksamensmotor), `ai.js` (AI-retting av langsvar), `home.js`, `formelark.js`, `manual.js` |
| `content/*.yaml` | **Oppgavene** – ett sett per fil. Det er her innhold redigeres. |
| `content/manual/*.yaml` | **Manualen** – `manual.yaml` (tittel og intro) og én fil per del (`01-…yaml`). |
| `data/exams/*.json`, `data/manual.json` | Generert fra `content/` av `tools/build.py` (ikke rediger for hånd) |
| `data/tables.json` | Tabeller A.1–A.6, generert av `tools/make_tables.py` (scipy) |
| `img/` | Figurer, generert av `tools/make_figures.py` |
| `vendor/katex/` | KaTeX 0.16 (MIT-lisens) |

## Legge til eller endre oppgaver

1. Rediger eller lag `content/<id>.yaml`. Se `content/v26.yaml` for formatet. Tekst skrives i enkel markdown med matte i `$...$` og `$$...$$`.
2. Kjør `python3 tools/build.py`. Skriptet validerer (poengsum i poengmal, riktige alternativ, temaer, bilder) og skriver JSON.
3. Test lokalt med `python3 -m http.server` og åpne <http://localhost:8000>.

Oppgavetyper:

- `langsvar`: `prompt`, `solution`, `rubric` (liste med `[poeng, tekst]` som summerer til `points`)
- `flervalg`: `prompt` og `options` (`text`, `correct`, `why`). Poeng: hvert riktig kryss gir `points/antall_riktige`, hvert feil kryss trekker like mye, og laveste sum er 0.

Temasett per tema (`tema-<id>`) genereres automatisk av `tools/build.py` fra alle oppgaver i tidligere eksamener og prøveeksamener, så de skal ikke skrives for hånd.

Temaer (`topics`) er definert i `data/topics.json` og brukes av studieradaren. Hvert tema peker til en hovedseksjon i manualen (`manual`).

## AI-retting av langsvar

Langsvar kan rettes av Claude, i øvingsmodus underveis og på resultatsiden etter levering (én og én eller «Rett alle langsvar med AI»). Modellen får oppgaveteksten (med figurer), løsningsforslaget, poengmalen og svaret, og gir poeng per kriterium i poengmalen (halve poeng tillatt, følgefeil godtas), en kort oppsummering, en liste over feil og mangler og tips om hva du bør øve på. AI-poengene brukes i resultatet og studieradaren, og du kan overstyre dem ved å huke av i poengmalen selv.

- Siden er statisk, så nettleseren kaller `api.anthropic.com` direkte med din egen API-nøkkel. Nøkkelen legges inn under «AI-innstillinger» og lagres bare i nettleserens localStorage, aldri i repoet.
- Standardmodell er `claude-sonnet-5-5`. Opus, Haiku eller en egendefinert modell-ID kan velges i innstillingene.
- Papirsvar: legg ved inntil 4 bilder av håndskrevet besvarelse. Bildene skaleres ned i nettleseren og lagres ikke.
- Uten nøkkel: «Kopier retteprompt» kopierer en ferdig prompt med oppgave, løsningsforslag, poengmal og svar som kan limes inn i Claude.
- Prompt og vurderingsformat ligger i `js/ai.js` (`SYSTEM` og verktøyet `registrer_vurdering`).

## Manualen

Hver seksjon har `id`, `title`, `keys`, `topics`, `practice` (lenker til oppgaver, f.eks. `'v26:1c'`) og `body` i markdown. Callout-bokser skrives slik:

```
:::metode Valgfri tittel
Innhold …
:::
```

Typer: `ide` (kjerneidé), `metode`, `pass` (pass på), `eksempel`, `eksamen`, `def`. Lest-status lagres i nettleseren og vises i studieradaren.

## Kilder

Oppgavetekstene fra tidligere eksamener tilhører UiB. Løsningsforslagene er våre egne. Dette er ikke en offisiell UiB-side.
