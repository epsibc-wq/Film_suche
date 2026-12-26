# 🎬 FilmSuche

Eine einzelne HTML-Datei: sucht in **allen derzeit existierenden Filmen** und zeigt, **wer sie streamt** – mit Direktsprung zum jeweiligen Streaminganbieter.

## Sofort loslegen
1. `index.html` doppelklicken (oder z. B. via `python3 -m http.server` serveen).
2. Beim ersten Start den **kostenlosen TMDB-API-Key** einfügen (Anleitung unten).
3. Suchen – fertig. Keine Server, kein Tracking, keine Cookies: alles läuft im Browser.

## API-Key holen (kostenlos, ~2 Minuten)
1. Kostenlosen Account auf [themoviedb.org](https://www.themoviedb.org/) erstellen.
2. [themoviedb.org/settings/api](https://www.themoviedb.org/settings/api) öffnen und kopieren, was du brauchst: „API Key (v3)" (kurze hex-Zahl) **oder** „API Read Access Token (v4)" (langer Text, beginnt mit `eyJ`).
3. In die App einfügen → „Verbinden". Der Key bleibt **nur lokal im Browser** (localStorage) und wird niemals hochgeladen oder committet.

## Features
- **Suche** in der kompletten TMDB-Datenbank (deutsche Titel & Beschreibungen), Infinite Scroll, Trending-Startseite
- **Wer streamt?** pro Land (Deutschland, Österreich, Schweiz, USA, Großbritannien), gruppiert in *Im Abo / Zum Mieten / Zu kaufen*
- **Direktlinks zum Film beim Anbieter:** Netflix, Prime Video, YouTube, Google Play Movies, Apple TV, Pluto TV haben eigene Such-Deep-Links; Disney+, Paramount+, MagentaTV, WOW, Sky & Co. laufen über den landesspezifischen JustWatch-Suchlink (JustWatch zeigt den Film mit echten Anbieter-Deep-Links)
- Dunkles Cinema-Design, mobil tauglich, funktioniert per Doppelklick offline-ish (nur die API-Antworten brauchen Internet)

## Datenquellen
- [The Movie Database (TMDB)](https://www.themoviedb.org/): Suche, Metadaten, Anbieter-Verfügbarkeit. This product uses the TMDB API but is not endorsed or certified by TMDB.
- JustWatch: Deep-Links für Anbieter ohne öffentliche Such-URL.

## Öffentlich hosten?
Kein Problem: Die Seite enthält keinen Key. Jeder Besucher trägt seinen eigenen (kostenlosen) TMDB-Key ein; er liegt dann nur in dessen Browser.

---
made by epsimc
