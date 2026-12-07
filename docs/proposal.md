# Rewind – Projekt-Proposal

Ryan J. · Dezember 2026

## Team

- Ryan J. (Einzelprojekt)

---

## 1. Ausgangssituation und Motivation

### 1.1 Ausgangssituation und Motivation

Millionen Menschen hören täglich Musik auf Spotify. Einmal im Jahr zeigt Spotify Wrapped die Lieblingssongs und Lieblingskünstler des aktuellen Jahres. Danach verschwinden diese Einblicke wieder, und wie sich der eigene Musikgeschmack über mehrere Jahre entwickelt hat, sieht man nirgends.

### 1.2 Problemstellung

- **Nur einmal im Jahr** – Wrapped erscheint im Dezember und deckt nur das aktuelle Jahr ab.
- **Keine langfristige Sicht** – Top-Songs, Top-Künstler und Genres über mehrere Jahre lassen sich nicht vergleichen.
- **Nur Ranglisten, keine Muster** – Bestehende Apps zeigen vor allem Top-Listen und Play-Zahlen. Welche Songs man ständig überspringt, welchen Künstlern man treu bleibt oder welche alten Songs zurückkommen, bleibt verborgen.
- **Kein Kontext** – Musik ist mit Lebensphasen verbunden, aber die bekannten Statistik-Apps verknüpfen die Zahlen kaum mit dem eigenen Leben.

---

## 2. Rahmenbedingungen

### 2.1 Rahmenbedingungen

- **Budget** – 0 €. Für den Spotify Development Mode braucht der Entwickler allerdings Spotify Premium.
- **Know-how (technisch)** – Erfahrung mit Java, TypeScript, Angular, Quarkus und SQL aus der HTL. Datenanalyse und Empfehlungslogik muss ich mir aneignen.
- **Know-how (fachlich)** – Ich bin selbst Musik-Enthusiast und kenne das Problem aus eigener Erfahrung.
- **Regelungen** – DSGVO für die hochgeladenen Hördaten, Nutzungsbedingungen der Spotify- und Last.fm-API.
- **Termine** – noch offen
- **Kooperationen und Partner** – /

### 2.2 Zielplattform

| Plattform | Technologie | Umgebung |
| --- | --- | --- |
| **Web** | TypeScript, Angular, Charts mit Chart.js oder ECharts | IntelliJ IDEA / WebStorm |

### 2.3 Architektur und Infrastruktur

- **Client-Server-Architektur** – Ein Java-Backend mit Quarkus stellt dem Angular-Frontend eine REST-API bereit.
- **Datenbank** – PostgreSQL speichert die importierte Hörgeschichte und zwischengespeicherte Daten der APIs.
- **Login** – Über Spotify OAuth.
- **Infrastruktur** – Backend läuft in Docker-Containern, automatische Builds über GitHub Actions.

### 2.4 Externe Datenquellen

| Kategorie | Quelle | Zweck |
| --- | --- | --- |
| **Hörgeschichte** | Spotify Extended Streaming History (Datenexport) | Jeder Play mit Datum und Hördauer über alle Jahre |
| **Genres und aktuelle Daten** | [Spotify Web API](https://developer.spotify.com/documentation/web-api/references/changes/february-2026) | Genres pro Künstler, aktuelle Top-Listen, zuletzt gehörte Songs |
| **Empfehlungen** | Last.fm API | Ähnliche Künstler und Songs, Genre-Tags |

Der Datenexport wird im Spotify-Konto unter Datenschutz angefordert und kann bis zu 30 Tage dauern.

---

## 3. Projektziele und Systemkonzept

### 3.1 Lösungsansatz

Die App ist eine Web-Anwendung, die die gesamte Spotify-Hörgeschichte auswertet. Im Prinzip ist es Spotify Wrapped, nur jederzeit verfügbar und über alle Jahre hinweg.

- **Frei wählbare Zeiträume** – Top-Songs, Top-Künstler und Genres für dieses Jahr, die letzten drei Jahre oder die gesamte Zeit.
- **Muster statt nur Ranglisten** – Skips, Treue zu Künstlern und Comebacks alter Songs werden sichtbar.
- **Kontext** – Hörphasen lassen sich mit eigenen Notizen verknüpfen.

### 3.2 Key Features

1. **Top-Listen für jeden Zeitraum** – Top-Songs, Top-Künstler und Top-Genres mit Anzahl der Plays und echter Hördauer.
2. **Import des Datenexports** – Hochladen der eigenen Extended Streaming History.
3. **Skip-Analyse** – Welche Songs überspringe ich immer nach wenigen Sekunden, obwohl sie in meinen Playlists sind? Berechnet über das Feld `ms_played`.
4. **Treue-Score** – Bei welchen Künstlern bleibe ich über Jahre dabei, und welche waren nur ein kurzer Hype?
5. **Comeback-Songs** – Songs, die ich früher ständig gehört und dann lange vergessen habe, und die jetzt wieder auftauchen.

### 3.3 Weitere Features (spätere Phasen)

- **Statistik mit Kontext** – Musik-Tagebuch mit Notizen zu Hörphasen, Vergleich zwischen zwei Jahren, Hörzeit nach Tageszeit und Wochentag
- **Sozial** – Geschmacks-Match mit Freunden in Prozent, Wer war zuerst Fan?
- **Entdecken** – Empfehlungen über Last.fm, Raus aus der Bubble, Genre-Landkarte
- **Ehrliche Zahlen** – Was ist mir mein Abo wert? (Kosten pro gehörter Stunde)

---

## 4. Chancen und Risiken (Marktanalyse)

### 4.1 Zielgruppe

- **Hauptzielgruppe** – Musik-Enthusiasten, die ihre Hörgewohnheiten über Jahre verstehen wollen.
- **Erster Nutzer** – ich selbst.

### 4.2 Marktsituation

- **Wrapped ist beliebt** – Der Jahresrückblick zeigt, dass Nutzer ihre eigenen Hördaten sehen wollen.
- **Einmal im Jahr reicht vielen nicht** – Deshalb gibt es bereits Apps wie stats.fm und Last.fm.
- **Spotify schränkt die API ein** – Neue Apps bekommen weniger Daten, eigene Lösungen müssen mit dem Datenexport arbeiten.

### 4.3 Konkurrenzanalyse

#### Spotify Wrapped

- **Gut** – Schön aufbereitet, direkt in Spotify, kostenlos.
- **Schlecht** – Nur einmal im Jahr, nur das aktuelle Jahr.
- **Mein Plan** – Rückblick jederzeit und über alle Jahre.

#### [stats.fm](https://support.spotistats.app/docs/import/spotify-import)

- **Gut** – Top-Listen, eigene Zeiträume, Play-Zählung, Import der gesamten Hörgeschichte.
- **Schlecht** – Der Import der gesamten Hörgeschichte braucht das kostenpflichtige Plus.
- **Mein Plan** – Auswertung der gesamten Hörgeschichte gratis, Fokus auf Muster wie Skips, Treue und Comebacks.

#### [Last.fm](https://www.last.fm/tools/downloads)

- **Gut** – Zeichnet Plays von Spotify und anderen Apps auf, Charts von 7 Tagen bis gesamt, ähnliche Künstler.
- **Schlecht** – Zählt erst ab der Verbindung mit Spotify, die Zeit davor fehlt.
- **Mein Plan** – Durch den Datenexport ist die Hörgeschichte ab dem ersten Tag dabei.

#### Fazit

Wrapped zeigt nur ein Jahr, stats.fm verlangt für die ganze Hörgeschichte Geld, und Last.fm kennt nur die Zeit ab der Verbindung. Meine App wertet die gesamte Hörgeschichte gratis aus und setzt den Schwerpunkt auf Muster und Kontext statt nur auf Ranglisten.

### 4.4 Chancen

- **Großes Interesse an eigenen Hördaten** – Wrapped wird jedes Jahr massenhaft geteilt.
- **Lernwert** – Datenimport, Datenanalyse, Charts, API-Anbindung und Empfehlungslogik in einem Projekt.
- **Portfolio** – Zeigt Full-Stack-Entwicklung mit echten, eigenen Daten.

### 4.5 Risiken und Gegenmaßnahmen

- **API-Einschränkungen** – Audio Features, Recommendations und Related Artists sind für neue Apps gesperrt → Empfehlungen über Last.fm.
- **Nutzerlimit** – Im Development Mode sind nur 5 Nutzer erlaubt → Fokus auf Portfolio statt öffentliche App, Kern-Features laufen ohne API über den Export.
- **Wartezeit auf den Export** – Bis zu 30 Tage → Export sofort anfordern, bis dahin mit den aktuellen Top-Listen der API entwickeln.
- **API-Änderungen** – Spotify kann die API jederzeit weiter einschränken → Daten cachen, Kernfunktionen vom Export abhängig machen statt von der API.

---

## 5. Planung

### 5.1 Zeitplan

- **Projektstart** – noch offen
- **Erstes MVP** – noch offen
- **Fertigstellung** – noch offen

### 5.2 Machbarkeit

Das Projekt ist als Einzelprojekt machbar, weil es nur eine Web-App ist und auf bekannter Technologie aus der HTL aufbaut. Die Kernfunktionen hängen am Datenexport und nicht an der eingeschränkten Spotify-API.

### 5.3 Meilensteine

1. **Meilenstein 1** – Datenexport anfordern, JSON-Dateien einlesen und in der Datenbank speichern.
2. **Meilenstein 2** – Top-Songs und Top-Künstler mit Plays und Hördauer für frei wählbare Zeiträume anzeigen.
3. **Meilenstein 3** – Genres über die Spotify API ergänzen und als Chart darstellen.
4. **Meilenstein 4** – Skip-Analyse, Treue-Score und Comeback-Songs.
5. **Meilenstein 5** – Empfehlungen über Last.fm, App online stellen, README schreiben.

### 5.4 Rollen

Alle Rollen (Frontend, Backend, Datenbank, Deployment) übernehme ich selbst.

### 5.5 Ressourcen und Lizenzen

- JetBrains-Studentenlizenz
- Spotify Premium (für den Development Mode)
- Spotify-Developer-Konto und Last.fm-API-Key (beide gratis)

---

## 6. Wirtschaftlichkeit

### 6.1 Kosten

- **Entwicklungskosten** – keine
- **Laufende Kosten** – Spotify Premium für den Development Mode, Hosting nur bei Veröffentlichung (z. B. ein günstiger VPS)

### 6.2 Nutzen

- **Für Nutzer** – Einblick in den eigenen Musikgeschmack über Jahre, jederzeit statt einmal im Jahr, ohne Abo.
- **Für mich** – Praxis mit Datenimport, Datenanalyse, Charts und API-Anbindung, und ein vorzeigbares Full-Stack-Projekt fürs Portfolio.

---

## Zukunftsidee – Karaoke/Remix-Maker

Ein eigenes, späteres Projekt, das einen Song in einzelne Spuren zerlegt, z. B. nur Gesang oder nur Beat. Mit Spotify geht das nicht, weil die Songs verschlüsselt sind und auch die Vorschau-Clips für neue Apps entfernt wurden.

- Nutzer laden eine eigene MP3 hoch
- Ein KI-Modell wie Demucs (Open Source, von Meta) trennt Gesang, Drums, Bass und Rest
- Läuft als eigener Python-Dienst, ohne Grafikkarte dauert ein Song einige Minuten

---

## Quellen

- [Spotify, Update on Developer Access and Platform Security (Februar 2026)](https://developer.spotify.com/blog/2026-02-06-update-on-developer-access-and-platform-security)
- [Spotify, Web API Changes Februar 2026](https://developer.spotify.com/documentation/web-api/references/changes/february-2026)
- [Spotify, Changes to the Web API (November 2024)](https://developer.spotify.com/blog/2024-11-27-changes-to-the-web-api)
- [stats.fm, Spotify Import Guide](https://support.spotistats.app/docs/import/spotify-import)
- [Last.fm, Track My Music](https://www.last.fm/tools/downloads)
