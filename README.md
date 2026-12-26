# FilmSuche — Filme suchen, Streamer finden

**made by epsimc** · eine einzige `index.html` · kein Server, kein Tracking, keine Cookies

## Wie es funktioniert
- **Standard: KEYLOS-Modus** — es muss **nirgendwo ein API-Key eingetragen werden**.
  Suche, Poster, Jahr, Genres und Besetzung kommen von **Wikipedia (de) + Wikidata**
  (öffentliche, keylose APIs mit CORS). „Wer streamt?" erscheint als Deep-Link-Buttons
  pro Anbieter (Netflix, Prime Video, Disney+, Apple TV+, YouTube, Google Play, Pluto TV)
  plus **JustWatch-Link** (1 Klick zur vollständigen Anbieterliste mit echten Deep-Links,
  landesspezifisch: DE/AT/CH/US/GB).
- **Optional: TMDB-Modus** — über das ⚙-Zahnrad kann ein kostenloser TMDB-Key hinterlegt
  werden; dann gibt es zusätzlich TMDB-Ratings und die Anbieterliste (Abo/Miete/Kauf)
  direkt auf der Seite. Der Key bleibt ausschließlich im localStorage dieses Browsers
  und wird niemals hochgeladen oder committet. Ohne Key läuft allesnormal im Keylos-Modus.
- **Tag-/Nacht-Modus** mit Umschalter oben rechts (wird gemerkt; initial folgt der System-Einstellung).
- **3D & Scroll:** Poster-Karten kippen in 3D beim Hover, bauen sich beim Scrollen
  gestaffelt zusammen (Tesla-artig), Hero-Titel montiert sich beim Laden, Hero parallaxt
  beim Scrollen. `prefers-reduced-motion` wird respektiert.

## Anbieter-Deep-Links (verifiziert 2026-12)
| Anbieter | Deep-Link |
|---|---|
| Netflix | netflix.com/search?q=… |
| Prime Video | primevideo.com/search/ref=atv_nb_sr?phrase=… |
| YouTube / Google Play / Apple TV+ / Pluto TV | eigene Such-URLs |
| Disney+, Paramount+, MagentaTV, WOW & Co | **JustWatch** (deren Such-URLs sind 404) |

## Nutzung
`index.html` einfach im Browser öffnen (Doppelklick) — oder statisch hosten
(GitHub Pages, Cloudflare Pages, any static host). Keine Build-Schritte.

## Datenquellen
Wikipedia/Wikidata (keylos) · optional The Movie Database (TMDB) · Anbieter-Verfügbarkeit über JustWatch-Deep-Links.
