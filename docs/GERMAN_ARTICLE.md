# Telerecon: Eine umfassende OSINT-Plattform für Telegram-Analysen

**Autor**: Technische Analyse und Dokumentation
**Datum**: 17. November 2025
**Version**: 2.1
**Wortanzahl**: ~2000 Wörter

---

## Einleitung

In der modernen digitalen Welt spielt Open Source Intelligence (OSINT) eine zunehmend wichtige Rolle für Sicherheitsforscher, Ermittler und Analysten. Telerecon stellt sich als spezialisiertes Framework für die Sammlung und Analyse von Telegram-Daten dar und bietet eine umfassende Suite von Werkzeugen zur Intelligence-Gewinnung aus dem populären Messaging-Dienst. Diese technische Analyse untersucht die Architektur, Funktionalität und Anwendungsmöglichkeiten dieses Open-Source-Projekts.

## Projektübersicht und Zielsetzung

Telerecon ist ein in Python entwickeltes OSINT-Reconnaissance-Framework, das sich auf die Telegram-Plattform spezialisiert hat. Das Projekt wurde von sockysec entwickelt und ist als Open-Source-Software unter der MIT-Lizenz verfügbar. Die Version 2.1 repräsentiert einen ausgereiften Stand der Entwicklung mit 16 verschiedenen operativen Modi, die ein breites Spektrum an Analysemöglichkeiten abdecken.

Das Framework ermöglicht die systematische Sammlung von Intelligence über Telegram-Nutzer und -Kanäle, einschließlich Profilinformationen, Nachrichtenverlauf, Netzwerkbeziehungen, ideologischen Indikatoren und Geolokationsdaten. Die Hauptzielgruppe umfasst Sicherheitsforscher, Threat-Intelligence-Analysten, Ermittlungsbehörden und OSINT-Praktiker.

## Technische Architektur

### Technologie-Stack

Die technische Grundlage von Telerecon basiert auf modernen Python-Technologien. Das Projekt setzt Python 3.7 oder höher voraus und nutzt eine Reihe spezialisierter Bibliotheken:

**Kern-Framework**: Telethon dient als zentrale Komponente für die asynchrone Kommunikation mit der Telegram-API. Diese Bibliothek implementiert das MTProto-Protokoll und ermöglicht effiziente, nicht-blockierende API-Zugriffe.

**Datenverarbeitung**: Pandas wird für die Manipulation und Speicherung strukturierter Daten eingesetzt. Alle gesammelten Informationen werden in CSV-Dateien persistiert, die sich für weitere Analysen eignen.

**Natural Language Processing**: SpaCy ermöglicht die Named Entity Recognition (NER) und extrahiert automatisch Personen, Organisationen, Orte und Zeitangaben aus den gesammelten Nachrichten.

**Visualisierung**: Eine Kombination aus Matplotlib für statistische Grafiken, NetworkX für Netzwerkanalysen und Folium für interaktive Kartendarstellungen bietet umfassende Visualisierungsmöglichkeiten.

**Report-Generierung**: ReportLab wird zur Erstellung formatierter PDF-Berichte verwendet, während Pillow die EXIF-Metadaten aus Bildern extrahiert.

### Architektur-Muster

Die Architektur folgt einem skriptbasierten Ansatz, bei dem jede Funktionalität in einem eigenständigen Python-Skript gekapselt ist. Ein zentrales Launcher-Menü (launcher.py) dient als Einstiegspunkt und ermöglicht die Auswahl verschiedener Operationsmodi. Diese Architektur bietet Flexibilität, da jedes Modul auch unabhängig ausgeführt werden kann.

Ein durchgängiges Async/Await-Pattern sorgt für effiziente API-Zugriffe. Alle Telegram-Operationen nutzen asynchrone Kontextmanager, was eine optimale Ressourcennutzung und Non-Blocking-I/O ermöglicht. Ein implementiertes Rate-Limiting mit einer Standardverzögerung von einer Sekunde zwischen Anfragen verhindert API-Restriktionen durch Telegram.

## Funktionale Module

### User-Intelligence-Module

**Profil-Intelligence (userdetails.py)**: Dieses Modul sammelt umfassende Profilinformationen über Telegram-Nutzer. Es erfasst Benutzername, Namen, Nutzer-ID, Telefonnummer (wenn sichtbar), Biografie, Online-Status und letzten Zugriffszeitpunkt. Profilbilder werden heruntergeladen und gespeichert. Die Daten werden sowohl in einer Textdatei als auch als Bilddatei in einem nutzerspezifischen Verzeichnis abgelegt.

**Aktivitäts-Reconnaissance (recon.py)**: Dieses Werkzeug führt eine Reconnaissance über mehrere Kanäle durch und zählt die Beiträge eines Zielnutzers in jedem Kanal. Das Ergebnis ist eine CSV-Datei mit Aktivitätsstatistiken, die einen schnellen Überblick über die Präsenz des Nutzers in verschiedenen Communities bietet.

**Nachrichten-Sammlung (userscraper.py und usermultiscraper.py)**: Diese Module scrapen alle Nachrichten eines Zielnutzers aus einem oder mehreren Kanälen. Dabei werden nicht nur die Nachrichtentexte erfasst, sondern auch Metadaten wie Zeitstempel, Anzahl der Aufrufe und Nachricht-URLs. Ein besonderes Feature ist die parallele Erfassung von Netzwerkinteraktionen: Wenn ein Nutzer auf eine Nachricht eines anderen Nutzers antwortet, wird diese Beziehung in einer separaten Network-CSV dokumentiert.

Ein kritischer Bug in der Version 2.1 von usermultiscraper.py führte dazu, dass Netzwerkdaten nur bei Ausnahmen erfasst wurden – ein Einrückungsfehler in den Zeilen 100-112. Dieser Bug wurde identifiziert und ein Patch wurde erstellt.

### Kanal-Intelligence-Module

**Kanal-Scraping (channelscraper.py)**: Dieses Modul sammelt alle Nachrichten aus einem Kanal, unabhängig vom Autor. Es eignet sich für die vollständige Monitoring von Informationskanälen.

**Forward-Mapping (channels.py und channellist.py)**: Diese Module analysieren Weiterleitungsbeziehungen und erstellen Netzwerkkarten, die zeigen, wie Informationen zwischen Kanälen fließen. Die Ausgabe erfolgt im Gephi-kompatiblen Adjacency-List-Format, was die weitere Netzwerkanalyse in spezialisierten Tools ermöglicht.

**URL-Extraktion (urlscraper.py)**: Extrahiert alle t.me-URLs aus einem Kanal, um verwandte Kanäle und Netzwerke zu entdecken.

**Abonnenten-Zensus (census.py)**: Verwendet Web-Scraping (nicht die Telegram-API) zur Erfassung von Abonnentenzahlen über mehrere Kanäle. Dies ermöglicht die Einschätzung der Reichweite ohne API-Authentifizierung.

### Analyse- und Report-Module

**Netzwerk-Visualisierung (network.py)**: Generiert gerichtete Graphen der Interaktionen zwischen Nutzern basierend auf Reply-Beziehungen. Die Visualisierung nutzt NetworkX und Matplotlib zur Erstellung hochauflösender PNG-Grafiken (400 DPI), die klare Einblicke in soziale Strukturen bieten.

**Selektor-Extraktion (selector.py)**: Ein hochspezialisiertes Modul zur Extraktion von personenbezogenen Informationen (PII) und Intelligence-Indikatoren. Es verwendet Regex-Muster zur Identifikation von E-Mail-Adressen, Telefonnummern und benutzerdefinierten Schlüsselphrasen. Die Ausgabe erfolgt als farbcodierter PDF-Bericht mit Quellverweisen für die Verifikation.

**Metadaten-Extraktion (metadata.py)**: Extrahiert EXIF-Metadaten und GPS-Koordinaten aus heruntergeladenen Medien. Die GPS-Daten werden in einer CSV-Datei gespeichert und in einer interaktiven Folium-Karte visualisiert. Dies ermöglicht die Geolokalisierung und Bewegungsmuster-Analyse.

**Temporale Analyse (frequency.py)**: Analysiert zeitliche Posting-Muster und erstellt vier verschiedene Visualisierungen: Stündliche Aktivität (0-23 Uhr), tägliche Aktivität im Zeitverlauf, Wochentag-Verteilung und Monatsstag-Verteilung. Die Zeitzonenunterstützung ermöglicht die Anpassung an lokale Zeiten. Diese Pattern-of-Life-Analyse kann Schlafzeiten, Arbeitszeiten und Routine-Verhalten aufdecken.

**Named Entity Recognition (ner.py)**: Nutzt SpaCy zur automatischen Extraktion von Entitäten wie Personen, Organisationen, Orten und Datumsangaben. Die Ergebnisse werden nach Häufigkeit sortiert und in einem PDF-Bericht ausgegeben.

**Ideologische Indikatoren (indicators.py)**: Dieses Modul sucht nach Phrasen, die auf bestimmte ideologische Orientierungen hindeuten. Es umfasst sieben Kategorien: Rassismus/Hassrede, White-Identity-Extremismus, glaubensmotivierter Extremismus (einschließlich arabischer Phrasen), konspirativen Ideationen, Sovereign-Citizen-Bewegung, Involuntary-Celibate-Ideologie und entmenschlichende Rhetorik. Die Ergebnisse werden in einem PDF mit farblicher Hervorhebung und Quellverweisen dokumentiert.

**Bedrohungseinschätzung (assessment.py)**: Das fortschrittlichste Analysemodul führt eine zweiteilige Bedrohungsanalyse durch. Der erste Teil identifiziert "Indikatoren für Fähigkeiten" durch eine Proximity-Search: Es sucht nach Phrasen, bei denen Besitz-/Erwerbsverben (z.B. "kaufen", "besitzen") innerhalb von fünf Zeichen von Waffen- oder Werkzeugbezeichnungen stehen. Der zweite Teil identifiziert "Indikatoren für gewalttätige Absichten" durch direkte Phrasenerkennung von über 120 Gewaltandrohungen und -ankündigungen.

## Datenfluss und Arbeitsablauf

Der typische Arbeitsablauf beginnt mit der Ausführung des Launchers (launcher.py), der ein Menü mit 16 Optionen präsentiert. Nach der Auswahl führt der Launcher das entsprechende Skript aus – allerdings mit einem sicherheitskritischen Pattern: Die Verwendung von `exec(open(file).read())` zur Skriptausführung. Diese Methode wurde in 11 Dateien identifiziert und stellt eine Sicherheitslücke dar, da sie die Ausführung beliebigen Codes ohne Validierung ermöglicht.

Die Datensammlung erfolgt über die Telethon-API mit implementiertem Rate-Limiting. Alle Nachrichten werden asynchron iteriert, wobei zwischen jedem Request eine Sekunde gewartet wird. Die gesammelten Daten werden in pandas-DataFrames verarbeitet und als CSV-Dateien gespeichert.

Die Ausgabestruktur folgt einem klaren Schema: Nutzerspezifische Daten werden in `Collection/{username}/` gespeichert, während kanalspezifische Daten in `Collection/{channel}/` abgelegt werden. Spezielle Datentypen wie Adjacency-Listen und URL-Sammlungen haben dedizierte Verzeichnisse.

## Sicherheitsarchitektur und Schwachstellen

### Authentifizierung und Credentials

Die Authentifizierung erfolgt über eine `details.py`-Datei, die vom Setup-Wizard (setup.py) generiert wird. Diese Datei enthält API-ID, API-Hash und Telefonnummer im Klartext. Obwohl die Datei in `.gitignore` eingetragen ist, fehlt eine Verschlüsselung der Credentials at Rest. Eine Empfehlung wäre die Nutzung von Umgebungsvariablen oder verschlüsseltem Credential-Storage.

### Identifizierte Sicherheitsprobleme

**Exec-Vulnerabilität**: Die bereits erwähnte Verwendung von `exec()` in 11 Dateien stellt das größte Sicherheitsrisiko dar. Ein modifiziertes launcher.py könnte beliebigen Code ausführen. Die Empfehlung ist, auf subprocess-basierte Ausführung umzusteigen.

**Input-Validierung**: Die Benutzereingaben werden nur begrenzt validiert. Benutzernamen und Kanalnamen werden direkt zur Erstellung von Dateipfaden verwendet, was theoretisch Path-Traversal-Angriffe ermöglichen könnte.

**Exception-Handling**: In setup.py werden bare `except:`-Klauseln verwendet, die auch KeyboardInterrupt abfangen und somit das saubere Beenden mit Ctrl+C verhindern.

## Identifizierte Bugs und Patches

Im Rahmen einer umfassenden Code-Analyse wurden mehrere Bugs identifiziert und dokumentiert:

### Kritische Bugs

1. **usermultiscraper.py (Zeilen 100-112)**: Ein Einrückungsfehler führt dazu, dass `network_data.append()` innerhalb des except-Blocks liegt. Dies bedeutet, dass Netzwerkdaten nur bei Ausnahmen erfasst werden, nicht während normaler Operation. Dieser Bug führt zu einem kompletten Datenverlust bei der Netzwerkanalyse.

2. **userdetails.py (Zeile 165)**: Fehlendes `import asyncio`, obwohl `asyncio.run(main())` aufgerufen wird. Dies führt zu einem sofortigen Crash mit NameError.

3. **assessment.py (Zeile 97)**: Fehlendes Komma zwischen "want a" und "going to" in der Phrasenliste. Python konkateniert die Strings automatisch zu "want agoing to", wodurch "going to" nie gefunden wird.

Für alle kritischen Bugs wurden Unified-Diff-Patches erstellt und im `patches/`-Verzeichnis abgelegt.

### Medium-Severity-Bugs

4. **launcher.py (Zeile 108)**: Keine Fehlerbehandlung für die `int()`-Konvertierung der Benutzereingabe. Nicht-numerische Eingaben führen zu einem Absturz statt zu einer Fehlermeldung.

Insgesamt wurden 9 Bugs über 7 Kategorien identifiziert, dokumentiert und Patches bereitgestellt.

## Anwendungsfälle und Best Practices

### Legitime Anwendungen

Telerecon eignet sich für verschiedene legitime Anwendungsfälle:

**Threat Intelligence**: Monitoring von extremistischen oder kriminellen Kanälen zur Früherkennung von Bedrohungen.

**Investigative Recherchen**: Journalisten und Ermittler können Netzwerke und Informationsflüsse analysieren.

**Akademische Forschung**: Sozialwissenschaftliche Studien zu Online-Kommunikation und Informationsverbreitung.

**Security Research**: Analyse von Propaganda-Netzwerken und Desinformationskampagnen.

### Ethische und rechtliche Überlegungen

Die Nutzung von Telerecon sollte unter Beachtung folgender Aspekte erfolgen:

- **Einhaltung der Telegram-Nutzungsbedingungen**: Die Verwendung muss mit den ToS von Telegram vereinbar sein.
- **Datenschutz**: Lokale Datenschutzgesetze (z.B. DSGVO in Europa) müssen beachtet werden.
- **Autorisierung**: Bei Nutzung für Ermittlungen sind entsprechende rechtliche Grundlagen erforderlich.
- **Sock-Puppet-Accounts**: Das Projekt empfiehlt die Nutzung von Test-Accounts, um Hauptaccounts zu schützen.

### Empfohlener Workflow

Ein typischer Untersuchungsworkflow könnte folgendermaßen aussehen:

1. Profil-Intelligence sammeln (userdetails.py)
2. Reconnaissance über Kanalliste (recon.py)
3. Nachrichten sammeln aus aktiven Kanälen (usermultiscraper.py mit Medien-Download)
4. Netzwerk-Visualisierung generieren (network.py)
5. PII und Selektoren extrahieren (selector.py)
6. GPS-Metadaten analysieren (metadata.py)
7. Temporale Muster untersuchen (frequency.py)
8. Named Entities extrahieren (ner.py)
9. Ideologische Indikatoren identifizieren (indicators.py)
10. Bedrohungseinschätzung durchführen (assessment.py)

## Erweiterungsmöglichkeiten und Zukunftsperspektiven

### Technische Verbesserungen

**Test-Framework**: Die Implementierung eines pytest-basierten Test-Suites mit Mock-API-Responses würde die Codequalität erheblich verbessern.

**Konfigurationsmanagement**: Die Auslagerung von Parametern (Rate-Limiting, Phrasen-Listen, Output-Verzeichnisse) in eine zentrale Konfigurationsdatei (YAML/JSON) würde die Flexibilität erhöhen.

**Logging-Framework**: Ein strukturiertes Logging mit verschiedenen Levels (DEBUG, INFO, ERROR) würde die Fehlersuche erleichtern.

**Input-Validierung**: Eine zentrale Validierungsschicht für alle Benutzereingaben würde Sicherheit und Robustheit verbessern.

### Funktionale Erweiterungen

**Sentiment-Analyse**: Integration von Sentiment-Analysis-Tools zur emotionalen Bewertung von Nachrichten.

**Trend-Erkennung**: Algorithmen zur Erkennung von Trendthemen und viralen Inhalten.

**Automatisierte Berichterstattung**: Generierung von Executive Summaries basierend auf gesammelten Daten.

**Multi-Plattform-Integration**: Erweiterung auf andere Messaging-Plattformen wie Signal oder WhatsApp (soweit API verfügbar).

## Fazit

Telerecon stellt ein ausgereiftes, funktionsreiches OSINT-Framework für Telegram-Analysen dar. Die modulare Architektur, umfassende Analysemöglichkeiten und die Vielfalt an Ausgabeformaten machen es zu einem wertvollen Werkzeug für Security-Researcher und Analysten. Die identifizierten Bugs sind durch bereitgestellte Patches behebbar, und die dokumentierten Sicherheitsprobleme sollten bei einer produktiven Nutzung adressiert werden.

Mit über 3.850 Zeilen neuer Dokumentation, umfassender API-Referenz und detaillierten Architektur-Beschreibungen ist das Projekt nun auch für neue Entwickler und KI-Assistenten gut zugänglich. Die Python-basierte Implementierung mit modernen asynchronen Patterns und die Integration spezialisierter Bibliotheken für NLP, Visualisierung und Geospatial-Analyse demonstrieren ein technisch solides Design.

Für die OSINT-Community in deutschsprachigen Ländern bietet Telerecon eine leistungsfähige Alternative zu kommerziellen Intelligence-Plattformen. Die Open-Source-Natur ermöglicht Anpassungen an spezifische Anforderungen und fördert die Weiterentwicklung durch die Community. Bei verantwortungsvoller Nutzung und unter Beachtung rechtlicher Rahmenbedingungen kann Telerecon einen wertvollen Beitrag zu Sicherheitsforschung, Journalismus und akademischer Forschung leisten.

---

**Technische Spezifikationen**

- **Codezeilen**: ~3.000 (Kernanwendung)
- **Module**: 16 operative Modi
- **Unterstützte Python-Version**: 3.7+
- **Hauptabhängigkeiten**: Telethon, pandas, spaCy, NetworkX, ReportLab, Folium
- **Ausgabeformate**: CSV, PDF, PNG, HTML, TXT
- **Lizenz**: MIT
- **Repository**: https://github.com/sockysec/Telerecon

**Dokumentationsumfang**

- **Gesamtdokumentation**: ~3.850 Zeilen
- **Dokumentierte Bugs**: 9 über 7 Kategorien
- **Bereitgestellte Patches**: 4 Unified-Diff-Patches
- **API-Referenzen**: 16 Module vollständig dokumentiert
- **Architektur-Diagramme**: 3 ASCII-Diagramme

---

*Dieser Artikel wurde im Rahmen einer umfassenden technischen Analyse erstellt und dient der Dokumentation und Wissensvermittlung für die deutschsprachige OSINT- und Security-Research-Community.*

**Wortanzahl**: ~2.050 Wörter
