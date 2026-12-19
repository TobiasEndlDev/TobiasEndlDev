# Tobias Endl

**Softwarearchitekt · Agentische Softwareentwicklung · C# · .NET** · Österreich

Ich richte Softwareentwicklung mit KI-Agenten so ein, dass ein Team mehr liefert und die Kontrolle über Qualität und Daten behält. Dafür gelten dieselben Grundsätze wie in jedem guten Team: klare Aufträge, getrennte Rollen, unabhängige Prüfung und feste Regeln dafür, welche Daten das Haus verlassen dürfen.

## Hintergrund

Von 2019 bis 2023 war ich im Architekturteam der WKO Inhouse, dem IT-Dienstleister der Wirtschaftskammern Österreichs. Wir haben das interne .NET-Framework entwickelt, auf dem rund sechs Entwicklungsteams Hunderte Fachanwendungen gebaut haben. Dazu kamen die Architektur- und Coding-Standards des Hauses sowie die Build- und Release-Abläufe. Danach habe ich als Full-Stack-Entwickler gearbeitet, mit Verantwortung von der Kundenanforderung bis zum Produktivbetrieb.

Seit 2024 arbeite ich eigenständig an Projekten rund um Automatisierung, seit 2025 mit dem Schwerpunkt agentische Softwareentwicklung. Die Erfahrung aus dem Architekturteam übertrage ich dabei auf KI-Agenten: Regeln so festlegen, dass viele Beteiligte verlässlich dasselbe Qualitätsniveau liefern.

## Nutzen für ein Unternehmen

- **Mehr Leistung pro Entwickler:** Mehrere Agenten arbeiten gleichzeitig an Umsetzung und Routine. Der Mensch entscheidet nur an wenigen, klar benannten Punkten.
- **Gleichbleibende Qualität:** Abgenommen wird nur, was automatische Prüfungen und ein unabhängiges Review bestanden hat. Aufträge und Review-Berichte liegen in den Repos und sind nachlesbar.
- **Beherrschtes Risiko:** Vor dem ersten Auftrag ist schriftlich festgelegt, welche Daten zu einem Cloud-Dienst dürfen. Ausnahmen gibt es nur schriftlich, befristet und von mir entschieden. Steuerbefehle an Agenten und an das Haus führt kein Sprachmodell selbst aus. Das übernimmt ein eigenes Programm mit fester Erlaubnisliste.

## Projekte

| Projekt | Worum es geht | Stand |
| --- | --- | --- |
| [Haushaltsbuch](https://github.com/TobiasEndlDev/haushaltsbuch-public) | Mein Vorgehen an einer echten App, vollständig nachlesbar: schriftlicher Auftrag, Umsetzung durch Agenten mit getrennten Rollen, unabhängiges Review. Die App rechnet mit Geld, deshalb ist jede Rechenregel durch Tests abgesichert. | erste Version im Einsatz, Angleichung an die bisherige App läuft |
| [KI-Leitstand](https://github.com/TobiasEndlDev/ki-leitstand-public) | Übersicht und Freigabestelle für mehrere gleichzeitig arbeitende Agenten: Der Leitstand zeigt, wer woran arbeitet und wer auf eine Freigabe wartet. Ausgeführt wird nur über ein eigenes Programm mit fester Erlaubnisliste. Als Oberfläche dient die Hausautomatisierung (Home Assistant). | im Einsatz |
| [Jarvis](https://github.com/TobiasEndlDev/jarvis-architecture-public) | Ziel: Aus einer App-Idee wird ohne laufende Betreuung eine geprüfte, ausgelieferte Android-App. Erstmals hat ein echter, kleiner Auftrag Planung, Umsetzung, Testlauf, Prüfung und Sicherheitsprüfung bestanden. Die automatische Prüf- und Auslieferungskette ist gebaut und in der Testumgebung erprobt. Das Repo beschreibt die Architektur, das System führe ich auf Anfrage vor. | im Aufbau, Phase 4 von 8 |
| Smart Home mit lokaler KI | Home Assistant mit Sprachsteuerung und einem Sprachmodell auf eigener Hardware. Agenten greifen über eine fest definierte Schnittstelle zu. | im Einsatz |

Die verlinkten Repos sind bereinigte Kopien meiner privaten Arbeits-Repos. Aufträge, Review-Berichte und Code sind dort nachlesbar.

## So arbeite ich mit Agenten

```mermaid
flowchart LR
    I[Schriftlicher Auftrag] --> K[Koordination]
    K --> U1[Umsetzung A]
    K --> U2[Umsetzung B]
    U1 --> G{Automatische Prüfungen}
    U2 --> G
    G --> R[Unabhängiges Review]
    R -->|Befunde| K
    R -->|bestanden| M[Abnahme durch den Menschen]
```

- **Schriftlicher Auftrag vor dem Code:** Jede Aufgabe beginnt mit einem Auftrag samt Nicht-Zielen und Abnahmekriterien.
- **Getrennte Rollen:** Wer umsetzt, prüft nicht selbst.
- **Daten zuerst einstufen:** Rot bleibt lokal, Gelb verlässt das Haus nur maskiert, Grün darf in die Cloud. Ausnahmen sind schriftlich begründet und befristet.
- **Der Mensch entscheidet:** Die Annahme des Auftrags und die Abnahme bleiben immer beim Menschen, ebenso jede Freigabe mit Risiko.

## Technik

C# · .NET · ASP.NET Core · EF Core · Blazor · .NET MAUI · React · TypeScript · PostgreSQL · SQL Server · Azure DevOps · Proxmox · Claude Code · MCP
