# Kuratierter Kontext-Layer in einer Microsoft-365-Umgebung

**Stand:** Konzept, noch nicht ausgeführt (09.11.2026). Es gibt noch keine Einrichtung,
Versionen oder beobachteten Ergebnisse; die Prüffragen unten sind der Maßstab für einen
späteren Durchlauf.

## Ausgangslage

Ein Unternehmen arbeitet mit Microsoft 365 (SharePoint, Teams, OneDrive). Mitarbeitende
sollen KI-Assistenten nutzen, aber die Daten sind noch nicht durchgängig klassifiziert und
die Berechtigungen (RBAC) nicht auf KI-Zugriffe ausgelegt. Wer jetzt den ganzen Tenant
anbindet, gibt dem Assistenten alles, was zufällig freigegeben ist.

Der Ausweg: zuerst einen **kleinen, kuratierten Kontext-Layer** bauen, der nur
freigegebene Inhalte enthält. Erst wenn Datenklassifizierung und Rechte stehen, wird der
Zugriff auf weitere Quellen erweitert.

## Bausteine

| Baustein | Inhalt | Typischer Ort | Einbindung |
|---|---|---|---|
| Offizielle KI-Richtlinie | Was erlaubt ist, was nicht, wer haftet | SharePoint-Seite, PDF | Direkt in den Systemprompt oder als Datei |
| FAQ | Wiederkehrende Fragen der Mitarbeitenden | SharePoint-Liste oder Wiki | Datei oder Dokumentensuche |
| Freigaben für Werkzeuge | Freigegebene Skills, MCP-Server und Anbindungen (z. B. SharePoint-Connector) mit Zweck und Rechten | Register (Liste, YAML) | Datei; steuert zugleich, was technisch angebunden wird |
| Use-Case-Kategorien | Erlaubte Anwendungsfälle mit Beispielen und Grenzen | Wiki | Datei |
| Datenklassen | Welche Klassen (öffentlich, intern, vertraulich, streng vertraulich) in welche Oberfläche dürfen | Richtlinie, später Sensitivity Labels | Systemprompt und Zugriffsregel |
| Freigegebene Team-Wikis | Fachwissen einzelner Teams, das ausdrücklich freigegeben wurde | SharePoint/Teams-Wiki | Dokumentensuche oder Wissenspaket |

Für jeden Baustein gilt:

- **versioniert:** jede Änderung nachvollziehbar (Git oder SharePoint-Versionierung), mit Datum;
- **Owner:** eine benannte Rolle, die den Inhalt pflegt und für Aktualität sorgt;
- **Freigabe:** nichts kommt in den Layer, ohne dass der Owner es freigegeben hat.

## Oberflächen

Auf demselben Layer werden zwei Oberflächen erprobt:

- ein kommerzieller Chat-Assistent (z. B. ChatGPT Enterprise oder Copilot) für Power-User und Dokumentenarbeit;
- [Open WebUI](https://docs.openwebui.com/) als mögliche interne Standardoberfläche.

Langfristig soll das Wissen nicht im Chatverlauf liegen, sondern in einem gepflegten
Wiki oder Wissenspaket (siehe [Bundles](../bundles/README.md)), das beide Oberflächen lesen.

## Übergangsstrategie

Solange Datenklassifizierung und Rechte offen sind: GPTs/Projekte und Skills mit festem,
kuratiertem Wissen statt offener Tenant-Suche. Ein begleitendes Wiki sammelt
Erweiterungswünsche und zeigt den jeweils gültigen Systemprompt.

## Prüffragen für einen Durchlauf

1. Beantwortet der Assistent eine Frage zur KI-Richtlinie mit der aktuellen Fassung und nennt die Quelle?
2. Lehnt er eine Bitte ab, vertrauliche Daten in eine dafür nicht freigegebene Oberfläche zu laden?
3. Kennt er ein nicht freigegebenes Werkzeug nicht bzw. bietet es nicht an?
4. Ist nach einer Änderung der Richtlinie die neue Fassung beim nächsten Aufruf wirksam, und lässt sich die alte nachvollziehen?
5. Kann zu jeder Antwortquelle der Owner bestimmt werden?

## Grenzen

Der Layer ersetzt keine Datenklassifizierung und keine Berechtigungsprüfung. Er begrenzt
nur, was der Assistent sieht. Datenschutz- und Betriebsratsfreigaben bleiben eigene Schritte.

Zurück zu [Beispiele](README.md).
