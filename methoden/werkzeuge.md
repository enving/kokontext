# Werkzeuge für Kontexteinbindung

Stand: 06.11.2026. Einordnung und Vorschlag: GPT-6.1-sol.
Die verlinkten Primärquellen wurden gelesen. Die Aufnahme ist ein Recherchebefund;
in Kokontext wurden diese Werkzeuge noch nicht integriert oder gegeneinander getestet.

## Kandidaten nach Aufgabe

Die Werkzeuge stehen als Optionen in der Sammlung. Yggy ist als eigenständige
Kontextschicht aufgenommen; die Beispiele weiter unten sind mögliche Anwendungen.

| Aufgabe | Kandidat und Primärquelle | Was er beiträgt | Was am eigenen Fall zu prüfen ist |
|---|---|---|---|
| Apps im Auftrag eines Nutzers abfragen und bedienen | [Composio](https://docs.composio.dev/docs/how-composio-works) | Werkzeugauswahl und verbundene Konten in einer Sitzung; Zugang auch über MCP | Kontoauswahl, erforderliche Rechte, Umfang und Herkunft der Ergebnisse |
| Externe Daten synchronisieren und APIs anbinden | [Nango](https://github.com/NangoHQ/nango) | Authentifizierung, API-Proxy, Werkzeuge, Synchronisation und Webhooks | Änderungs- und Löschabgleich, Rechte im Zielindex, Betrieb der Synchronisation |
| Unternehmenswissen als Graph bereitstellen | [Yggy (yggy.tech)](https://yggy.tech/), [SDK und API-Umfang](https://github.com/yggy-tech/yggy-sdk-go) | Dokumente, extrahierte Fakten, Entitäten, Abfragen und Chat über eine API | Quellenbelege, Aktualisierung, Widersprüche und Zugriff je Nutzer |
| Zeitabhängige Beziehungen und Gedächtnis selbst bauen | [Graphiti](https://github.com/getzep/graphiti) | Kontextgraphen mit Herkunft und zeitlicher Gültigkeit; [Zep](https://www.getzep.com/platform/graphiti/) ist die verwaltete Plattform dazu | Eigener Betriebsaufwand, veraltete Fakten, Löschung und Zugriffstrennung |
| Eine eigene Such- und Antwortpipeline zusammenstellen | [Haystack](https://docs.haystack.deepset.ai/docs/intro) | Komponenten für RAG, Suche, Werkzeuge und Agenten | Auffindbarkeit der Belege, Auswahl der Textstellen und Antwortqualität getrennt messen |
| Dokumente für die weitere Verarbeitung aufbereiten | [Docling](https://docling-project.github.io/docling/) | Dokumentkonvertierung, Struktur, Tabellen und OCR | Lesereihenfolge, Tabellenwerte, fehlende Seiten und Rückverweis zum Original |
| Entwicklerdokumentation passend zur Bibliotheksversion abrufen | [Context7](https://github.com/upstash/context7) | Dokumentation und Codebeispiele für Entwicklungsagenten | Abdeckung der konkreten Bibliothek und Version, Nachweis der Originalquelle |

Dateien und [Bundles](../bundles/README.md) bleiben ein zusätzlicher Weg: vorab
ausgewähltes Wissen direkt bereitstellen. Dafür ist nicht zwingend ein weiterer
Dienst nötig.

## Composio und Yggy zusammen denken

Composio stellt App-Zugänge bereit. Eine Sitzung verbindet Nutzer, verfügbare
Werkzeuge, Konten und Ausführungszustand. Der Agent kann benötigte Werkzeuge erst
zur Laufzeit suchen. Authentifizierung und Token-Erneuerung werden vom Dienst
verwaltet. [Sitzungen](https://docs.composio.dev/docs/how-composio-works),
[Authentifizierung](https://docs.composio.dev/docs/authentication).

Yggys öffentliches SDK dokumentiert unter anderem Dokument-Upload, extrahierte
Fakten, Entitäten und Abfragen auf Projekt- oder Organisationsebene. Das ermöglicht
eine gemeinsame Wissensschicht hinter unterschiedlichen Anwendungen.
[SDK und API-Umfang](https://github.com/yggy-tech/yggy-sdk-go).

**Architekturvorschlag (GPT-6.1-sol, 06.11.2026; ungetestet):** Ein Agent liest
aktuellen Vorgangskontext über Composio und fragt zugehöriges Hintergrundwissen
bei Yggy ab. Ein Beispiel wäre eine aktuelle Aufgabe aus einem Ticketsystem plus
die dazugehörigen Produkt- und Prozessinformationen aus der Wissensschicht.
Ein automatischer Datenfluss von Composio nach Yggy müsste eigens gebaut und
geprüft werden.

Für den Vergleich ergeben sich zwei verschiedene Fragen:

- **Live-Zugriff oder Wissensschicht?** Wann genügt die direkte App-Abfrage,
  wann hilft vorheriges Strukturieren und Verknüpfen? Aktualität, Quellen und
  Aufwand am selben Vorgang prüfen.
- **Welche Wissensschicht?** Yggy gegen eine selbst gebaute Haystack-Pipeline
  oder Graphiti anhand derselben Quellen und Fragen prüfen. Composio kann
  dabei als gemeinsamer App-Zugang dienen.

## Sinnvolle erste Beispiele

Vorschläge von GPT-6.1-sol, 06.11.2026; noch keine implementierten Integrationen:

1. **Composio:** Eine Frage zu einem Vorgang mit zwei bewusst getrennten
   Nutzerkonten beantworten. Ergebnisse und verwendetes Konto nachvollziehen.
2. **Yggy und direkte Dateien:** Dieselbe Sachfrage aus einem kleinen,
   synthetischen Korpus beantworten; Fundstellen und Aktualisierungen vergleichen.
3. **Composio plus Yggy:** Aktuellen Vorgang und Hintergrundwissen verbinden.
   Prüfen, ob Belege beider Quellen in der Antwort erhalten bleiben.
4. **Docling plus Haystack:** Ein Dokument mit Tabellen aufbereiten, durchsuchen
   und die Antwort bis zur ursprünglichen Tabelle zurückverfolgen.
5. **Graphiti:** Einen geänderten Sachverhalt einspielen und Fragen nach dem
   früheren sowie dem aktuellen Stand stellen.

Zurück zu [Methoden](README.md) oder [Kokontext](../README.md).
