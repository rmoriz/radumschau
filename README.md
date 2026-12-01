# Lisa / Radumschau

**Eine Redaktion, die von selbst läuft.**

Montags bis freitags liest eine KI-Journalistin namens Lisa Radieschen die
Rathaus-Umschau der Stadt München, filtert alles zum Thema Radverkehr heraus,
kommentiert es mit Haltung und veröffentlicht das Ergebnis — als Fediverse-Post,
als gesprochene Podcast-Folge, als YouTube-Video und auf einer eigenen Website.
Ohne Redaktion dazwischen. Seit Juli 2025.

📖 [English version](README_EN.md)

---

## Was hier automatisch passiert

Ein Dokument kommt rein, vier Formate kommen raus — Mo–Fr ab 12:30, ohne
Eingriff. Die Schritte laufen nacheinander, nicht parallel: Jeder beginnt erst,
wenn der vorherige sein Ergebnis abgelegt hat.

| # | Schritt |
| --- | --- |
| 1 | **12:30** — Das offizielle PDF der Rathaus-Umschau wird geladen. Es erscheint oft verspätet, deshalb wartet die Pipeline bis zu zwei Stunden und versucht es erneut. |
| 2 | **danach** — Layout-Erkennung und OCR wandeln das PDF in strukturiertes Markdown; ein Sprachmodell macht daraus ein JSON mit Zusammenfassung, Meldungen, Terminen und einem fertigen Social-Media-Beitrag. |
| 3 | **danach** — Ein Bot prüft, ob es für diese Ausgabe schon einen Post gibt, und veröffentlicht genau einmal pro Ausgabe im Fediverse. |
| 4 | **danach** — Der Beitrag wird gesäubert, in eine Sprechfassung umgeschrieben, von zwei Stimmen gesprochen, mit Musik und Einspielern gemischt und als Folge mit Kapitelmarken veröffentlicht. |
| 5 | **danach** — Aus der Folge entsteht ein Video mit Standbild und Originalton, das auf YouTube hochgeladen wird. |
| 6 | **danach** — RSS-Feed, Podcast-Plattformen und Website ziehen automatisch nach. |

Alles ist wiederholbar: Jeder Schritt erkennt, was schon erledigt ist, und
macht nur den Rest. Ein abgebrochener Lauf setzt dort fort, wo er aufgehört
hat, statt von vorn zu beginnen.

---

## Die Kette

```
Rathaus-Umschau (PDF)
        │
        │  Layout + OCR → Markdown → Sprachmodell
        ▼
   strukturiertes JSON ──► Social-Media-Post (Fediverse)
        │
        │  Umschreiben → Sprachsynthese → Mischen
        ▼
   Podcast-Folge (AAC, Kapitel, Cover) ──► RSS-Feed
        │                                   │
        │  Standbild + Originalton          │  Abo-Liste im Browser
        ▼                                   ▼
   YouTube-Video                      radumschau.de + Podcast-Apps
```

Ein Beitrag, vier Ausspielwege, eine Quelle. Jede Folge verlinkt zurück auf
ihren Ursprungsbeitrag.

---

## Der Stack

| Ebene | Werkzeug | Warum |
| --- | --- | --- |
| Dokumente | **Docling** (Layout-Analyse, Tabellen, OCR) | Ein Kommunal-PDF ist kein Fließtext. Layout, Spalten und Tabellen müssen verstanden werden, bevor ein Modell etwas Sinnvolles damit tun kann. |
| Text | **OpenRouter** mit Haupt- und Fallback-Modell | Modellwahl ohne Anbieterbindung, Ausfallsicherheit bei Rate-Limits, kostenlose Modelle als Standard. |
| Publishing | **Buntspecht** (Bun/TypeScript, Mastodon + Bluesky) | Ein Bot-Framework mit Providern, Middleware, Dedupe und Cache — wiederverwendbar für jedes Thema. |
| Sprache | **Gemini 3.8 Flash TTS** über OpenRouter, **ffmpeg** | Zwei Sprecher, 48 kHz, Loudness-Normalisierung, Kapitelmarken, Musikbett — Radio-Handwerk als Code. |
| Ablage | **S3-kompatibler Objektspeicher** | Öffentlich lesbare Folgen, privates Schreiben, harte Quota, keine Serverpflege. |
| Video | **Headless Chromium** + **ffmpeg** + **YouTube Data API** | Ein Standbild, einmal gerendert, als Video geloopt: vier Sekunden statt 86 pro Folge. |
| Website | **eine statische HTML-Datei** | Kein Build, kein Framework, kein Tracking. Die Folgenliste liest den Feed im Browser. |
| Betrieb | **Docker**, **systemd-Timer**, **Chef**, **nginx/Caddy**, **Let's Encrypt** | Reproduzierbare Container, geplante Läufe, deklarative Hosts, TLS ohne Handarbeit. |
| Transparenz | Bot-Kennzeichnung, KI-Hinweis, Synthetic-Media-Flag | Was von KI kommt, sagt es auch — im Profil, in jeder Folge, in den Videometadaten. |

---

## Die Repositories

Sechs Repositories, ein Ergebnis. Jeder Baustein ist eigenständig lauffähig und
hängt nur am Ergebnis des vorherigen, nicht an dessen Code.

| Repository | Aufgabe |
| --- | --- |
| **rubot** | PDF rein, strukturiertes JSON raus: Download, Layout-Erkennung, OCR, Sprachmodell, Cache, Wiederholungen. |
| **buntspecht** | Der Publishing-Bot: Provider, Middleware, Dedupe, Cache, mehrere Plattformen. Für Lisa ist nur ein Provider davon im Einsatz. |
| **lisa-podcast** | Die Podcast-Fabrik: Sprechtext, zwei Stimmen, Musik, Mischung, Upload, RSS-Feed. |
| **lisa-video-podcast** | Die Video-Fabrik: Standbild, Originalton, YouTube-Upload mit Zustand und Doppel-Upload-Schutz. |
| **radumschau.de** | Die Website: eine statische Datei, Abo-Links, Folgenliste, Infrastruktur-Unterseite. |
| **Betrieb** | Infrastruktur als Code: Container, geplante Läufe, Reverse Proxy, TLS, Deployment. |

Dazu zwei Projekte außerhalb dieser sechs: **radlschau** stellt Lisas Beiträge
neben denen der Meldeplattform Radverkehr — dieselbe Quelle, andere Oberfläche.
Und diese Übersicht selbst.

Alle Projekte stehen unter **AGPL-3.0**. Der Quellcode ist derzeit nicht
öffentlich; Einsicht und Weitergabe regeln wir projektbezogen.

---

## Was daran Ingenieursarbeit ist

**Idempotenz statt Hoffnung.** Jeder Lauf prüft zuerst, was schon existiert:
ein Schlüssel pro Ausgabe verhindert Doppelposts, Text-Hashes verhindern
unnötiges Neusprechen, Upload-Marker verhindern doppelte Uploads, ein lokaler
Zustand plus ein Abgleich im Zielkanal verhindern doppelte Videos. Ein
Neustart ist ein normaler Betriebszustand, kein Notfall.

**Sichtbares Scheitern.** Lieber ein Exit-Code und eine alte, intakte Datei als
ein halb überschriebener Zustand. Wenn nur das Umschreiben scheitert, entsteht
trotzdem eine Folge mit festem Text — der Ausfall bleibt sichtbar, statt still
zu verschwinden.

**Kostenbewusstsein.** Textmodelle laufen kostenlos oder günstig, bezahlt
werden nur Umschreiben und Sprachausgabe. Die Website erzeugt null
Fremdanfragen, die Folgen liegen im eigenen Speicher, nicht bei einem
Podcast-Hoster.

**Redaktionelle Leitplanken.** Die Persona hat eine Haltung, aber keine
Freiheit bei Fakten: Quellen werden verlinkt, Termine werden deterministisch
gegen Datum und Zeitfenster geprüft, unsichere Einträge landen in einem
Prüfstatus statt in der Folge. Ein Modell darf formulieren, nicht erfinden.

**Datenschutz als Default.** Keine Analytics, keine Cookies, keine externen
Schriften, keine Embeds. Was nicht gebraucht wird, wird nicht eingebaut.

**Nachvollziehbarkeit.** Jeder Lauf schreibt Protokoll, jeder Zustand liegt
als Datei, jede Stufe ist einzeln fahrbar und mit `--dry-run` prüfbar.

---

## Zahlen

| | |
| --- | --- |
| Dauerbetrieb | seit Juli 2025, Mo–Fr |
| Beiträge im Fediverse | über 460 |
| Podcast-Folgen | 5 (Start Ende November 2026), je 3–4 Minuten |
| Video-Folgen | 5, öffentlich auf YouTube |
| Ausspielwege | Fediverse, RSS, Spotify, Apple Podcasts, Deezer, Amazon Music, YouTube, Castbox, Overcast, AntennaPod, Pocket Casts |
| Repositories | 6, jeder Baustein eigenständig lauffähig |
| Website | 1 HTML-Datei, 0 Fremdanfragen |
| Redaktionsaufwand pro Tag | 0 Minuten |

---

## Grenzen

Das Projekt ist ein Experiment und sagt das auch:

- **Niemand liest vor der Veröffentlichung gegen.** Deshalb steht der
  KI-Hinweis in jeder Folge und im Profil.
- **Kein Archiv, keine Transkripte, keine Volltextsuche.** Der Feed zeigt die
  jüngsten 14 Folgen.
- **Video-Uploads laufen kontrolliert**, nicht im Stundentakt — das
  YouTube-Kontingent liegt bei sechs Uploads pro Tag.
- **Ein Thema, eine Stadt.** Die Mechanik ist übertragbar, der Prompt ist es
  nicht.

---

## Übertragbar

Dieselben Bausteine tragen andere Themen: Verbandsrundschreiben,
Behördenveröffentlichungen, Produktankündigungen, Bauleitplanung,
Förderprogramme, Sitzungsprotokolle. Überall, wo regelmäßig ein PDF oder eine
Webseite erscheint und daraus ein Text, ein Audio, ein Video und ein Feed
werden soll, funktioniert die Kette unverändert.

Interessant für alle, die

- Dokumente mit schwierigem Layout zuverlässig auswerten wollen,
- Inhalte automatisiert, aber mit klarer redaktioneller Linie veröffentlichen,
- Podcast- oder Video-Produktion ohne manuelle Schnittarbeit brauchen,
- eine Pipeline wollen, die nach einem Abbruch einfach weiterläuft,
- KI-Inhalte transparent kennzeichnen müssen.

Kontakt und mehr: [roland.io](https://roland.io/) · [github.com/rmoriz](https://github.com/rmoriz)

---

## Herkunft

Alle Projekte stehen unter AGPL-3.0; der Quellcode ist derzeit nicht
öffentlich. Die Folgen erscheinen unter CC BY-NC-SA 4.0.
Die Beiträge entstehen mit KI und werden redaktionell nicht überprüft.

- Profil: <https://social.entrypoint.sh/@lisa_radieschen>
- Podcast: <https://radumschau.de/>
- Feed: <https://dl.radumschau.de/podcast/feed.rss>
- YouTube: <https://www.youtube.com/@Radumschau>
