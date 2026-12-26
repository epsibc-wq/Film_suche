# FilmSuche — Filme suchen, Streamer finden

**made by epsimc** · eine einzige `index.html` · kein Server, kein Tracking, keine Cookies
**Kein API-Key wird nirgendwo eingetragen — die Seite ist zu 100 % keylos.**

## Wie es funktioniert
- **Zwei Suchmodi, ein Hebel:** Über den animierten Umschalter (Hebel) oben wechselst du
  zwischen **Titelsuche** und **Stichwortsuche**. Der Hebel schiebt sich mit Feder-Animation,
  die Genre-Chips fahren beim Wechsel in den Stichwort-Modus ein und aus.
- **Titelsuche:** Wikipedia-Volltext (Cirrus) über alle existierenden Filme, 50 Treffer pro Seite,
  Infinite-Scroll; Poster, Jahr, Genres und Besetzung von Wikipedia + Wikidata.
- **Stichwortsuche:** 12 Genre-Chips (Action, Komödie, Drama, Science-Fiction, Horror, Thriller,
  Liebesfilm, Animation, Krimi, Krieg, Western, Fantasy). Suche läuft über die **Wikidata-SPARQL**
  (`query.wikidata.org`, keylos, CORS offen) über **alle Filme der Welt** — nicht nur die mit
  deutschem Wikipedia-Artikel. Genre-Tags auf Karten und im Detail-Modal sind klickbar.
- **Wer streamt?** Deep-Link-Buttons pro Anbieter (Netflix, Prime Video, Disney+, Apple TV+,
  YouTube, Google Play, Pluto TV) plus **JustWatch-Link** (1 Klick zur vollständigen,
  landesspezifischen Anbieterliste: DE/AT/CH/US/GB).
- **Tag-/Nacht-Modus** mit Umschalter oben rechts (wird gemerkt; initial folgt der System-Einstellung).
- **3D & Scroll:** Poster-Karten kippen in 3D beim Hover, bauen sich beim Scrollen gestaffelt
  zusammen (Tesla-artig), Hero-Titel montiert sich beim Laden, Hero parallaxt beim Scrollen.
  `prefers-reduced-motion` wird respektiert.

## Anbieter-Deep-Links (verifiziert 2026-12)
| Anbieter | Deep-Link |
|---|---|
| Netflix | netflix.com/search?q=… |
| Prime Video | primevideo.com/search/ref=atv_nb_sr?phrase=… |
| YouTube / Google Play / Apple TV+ / Pluto TV | eigene Such-URLs |
| Disney+, Paramount+, MagentaTV, WOW & Co | **JustWatch** (deren Such-URLs sind 404) |

## Nutzung
`index.html` einfach im Browser öffnen (Doppelklick) — oder statisch hosten
(GitHub Pages, Cloudflare Pages, any static host). Keine Build-Schritte, keine Keys, keine Konfiguration.

## Datenquellen (alle öffentlich & keylos)
Wikipedia (de) Volltextsuche · Wikidata API (Labels, Claims, Sitelinks) · Wikidata SPARQL (Genre-Abfragen)
· Anbieter-Verfügbarkeit über JustWatch-Deep-Links.

## Hinweis Rate-Limit
Sehr schnelle aufeinanderfolgende Suchen können beim öffentlichen Wikipedia-API-Rate-Limit (429)
kurz leer laufen — ein erneuter Suchvorgang nach wenigen Sekunden liefert dann.