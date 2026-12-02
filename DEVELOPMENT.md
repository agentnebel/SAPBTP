# SAP BTP: Entwicklung mit KI, Groovy und Python

Zusätzlich zu [AGENTS.md](AGENTS.md) verwenden. Redaktioneller Stand: 2026-12-02. Keine Aussage in dieser Datei ersetzt den Test in der tatsächlich verwendeten Runtime.

## 1. Vor dem ersten Patch

1. Ziel, fachlichen Vertrag und erlaubten Änderungsumfang verstehen.
2. Vorhandene Repository-Regeln, Dateien, Aufrufer, Tests und Konventionen tatsächlich lesen. Nicht aus Dateinamen auf Implementierungen schließen.
3. Runtime, Script-Step-/SDK-Version, Abhängigkeiten und Ausführungsort prüfen. Vorhandene SAP-Standardbausteine oder vorhandenen Code bevorzugen.
4. Den kleinsten notwendigen Patch wählen. Keine unbeauftragten Refactorings, Upgrades, Frameworks oder Infrastruktur.
5. Für nicht-triviale Logik mindestens einen ausführbaren, zum Fehler passenden Check liefern. Vorhandene Tests erweitern; andernfalls reicht häufig ein kleiner Standardbibliothek-Test oder Selbsttest.

Clean Core beachten: freigegebene APIs und Erweiterungspunkte, minimale Kopplung, keine internen Runtime-Klassen oder direkten Standardmodifikationen als bequeme Abkürzung.

## 2. Schnittstellen und Datenverarbeitung

- Request/Response-Vertrag, Schema, Pflichtfelder, Nullwerte und leere Payloads ausdrücklich behandeln. Fehler am Vertrauensübergang abweisen.
- REST und OData sowie OData-Versionen nicht gleichsetzen. Paging, Filter, CSRF, ETags, Batch und Transaktionsverhalten nur gemäß konkretem Vertrag implementieren.
- Fachliche Schlüssel, Idempotenz und Verhalten bei Wiederholung definieren. Ein Timeout kann nach einer bereits erfolgten Zieländerung eintreten.
- Timeouts, Größenlimits und begrenzte Retries mit nachvollziehbarer Strategie vorsehen. Keine unendlichen Schleifen oder blinden Wiederholungen von Schreiboperationen.
- Datum, Zeitzone, Zeichencodierung und Dezimaldarstellung festlegen. Bei Geld, Kursen und Mengen die erforderliche Genauigkeit erhalten; keine unbegründete Rundung oder implizite Gleitkomma-Konvertierung.
- XML namensraumgerecht verarbeiten, nicht per Regex umschreiben. Externe Entitäten und nicht benötigte DTD-Verarbeitung sicher unterbinden; Parser und Version berücksichtigen.
- CSV mit einem CSV-Parser lesen: Trennzeichen, Quotes, Zeilenumbrüche, BOM und führende Nullen bewusst behandeln. Tabellenexporte bei Bedarf gegen Formula Injection absichern.
- JSON als strukturierte Daten behandeln. Fehlende Werte nicht ungefragt mit fachlich plausibel wirkenden Werten ersetzen.
- Logs auf notwendige Metadaten beschränken. Keine Credentials, Authorization-Header, vollständigen URLs mit Geheimnissen oder realen Payloads ausgeben.

## 3. Cloud Integration und Groovy

### Standard vor Skript

Zuerst prüfen, ob Content Modifier, Router, Message Mapping, unterstützte Adapterfunktionen oder andere Standardbausteine das Problem bereits sauber lösen. Groovy verwenden, wenn dadurch die konkrete Aufgabe verständlicher und wartbarer wird, nicht als Standardantwort auf jedes Mapping.

### Runtime und Message API

Die SAP-Dokumentation „Define a Local Script Step“ nennt beim Abruf am 2026-12-02:

- Script Step **1.1**: Groovy Runtime **2.4.21**.
- Script Step **2.0**: Groovy Runtime **4.0.29**.

Dies ist ein dokumentierter Stand, kein Tenant-Read-back und keine dauerhafte Versionsgarantie. Vor einer Umsetzung den tatsächlichen Script Step und die dazu unterstützte API prüfen. Aus einem Groovy-Upgrade nicht ungeprüft auf kompatible Imports, Klassen und Methoden schließen. Keine pauschale Migration ohne Auftrag.

Für jeden konkreten Codevorschlag angeben:

```text
Einbauort im iFlow und Script Step:
Geprüfte Runtime-/API-Annahme und Fundstelle:
Benötigte Header mit Namen und Typ:
Benötigte Exchange Properties mit Namen und Typ:
Eingabe, Ausgabe und beabsichtigte Seiteneffekte:
Verhalten bei Nullwerten, leerer oder ungültiger Eingabe:
Teststatus und noch nötiger Tenant-Test:
```

Die Header-/Property-Namen eines Beispiels ausdrücklich als selbst definierte Schnittstelle kennzeichnen, sofern sie keine dokumentierten SAP-Felder sind. Passende unterstützte `Message`-API verwenden; keine internen Klassen und keine aus einem anderen Script-Step-Kontext kopierten Imports als sicher darstellen. Bei lokal typisierten Tests die passende SAP-API-Definition einbinden, keine Scheinsicherheit durch einen unvollständigen Mock erzeugen.

### Payload, Header und Properties

- Header können je Adapter und Konfiguration weitergegeben werden. Interne Steuerdaten nicht unbedacht als ausgehende Header verwenden; vertrauliche Werte nicht in Header kopieren.
- Benötigte Properties gezielt lesen und schreiben. Bestehende Header, Properties und Payload nur im vereinbarten Umfang verändern.
- Payload-Typ, Zeichencodierung und Folgekomponenten beachten. Ein gelesener Stream ist nicht automatisch erneut lesbar.
- Bei JSON nach SAP-Empfehlung geeignete Reader-Verarbeitung prüfen. Ein Reader allein macht einen anschließend vollständig materialisierten JSON-Baum nicht zu einer konstant speichernden Streaming-Lösung.
- Große Payloads, Splitter, Multicast und Sammeloperationen auf Speichervervielfachung prüfen. Größenbegrenzung und gegebenenfalls Paging oder echte inkrementelle Verarbeitung vorsehen.
- MPL-Payload-Attachments und Trace nicht standardmäßig hinzufügen. Freigegebenes Debugging zeitlich begrenzen, Daten minimieren und anschließend zurücksetzen.

### Fehler und Test

- Ungültige Eingaben mit verständlicher, nicht sensitiver Fehlermeldung behandeln. Exceptions nicht schlucken und anschließend fälschlich Erfolg melden.
- Exception Subprocess, End-Events und Receiver-Verhalten gemeinsam betrachten. Fachliche Ablehnung getrennt vom technischen Transport behandeln.
- Tests mindestens für Normalfall, null/leer, fehlerhaftes Format, fehlendes Pflichtfeld und unverändert zu erhaltende Daten vorsehen, soweit diese Fälle zur Logik passen.
- Reine Transformationslogik lokal mit passenden Groovy-/Java-Versionen prüfen. Vorhandenes Spock/JUnit nutzen, falls bereits installiert; kein neues Testframework für eine triviale Funktion einführen.
- Lokaler Mock-Test beweist weder Adapterverhalten noch SAP-API-Kompatibilität. Zusätzlich einen freigegebenen DEV-iFlow-Test und fachlichen Zielnachweis vorsehen.

## 4. Python-Skripte

### Ausführung und Abhängigkeiten

- Tatsächliche Python-Version und freigegebene Ausführungsumgebung prüfen. Skripte mit SAP-Zugriff nicht ungefragt auf privater Infrastruktur ausführen.
- Standardbibliothek und vorhandene Abhängigkeiten bevorzugen: etwa `argparse`, `csv`, `json`, `decimal`, `datetime`, `pathlib` und `unittest`. Eine neue Library nur mit konkretem Nutzen ergänzen.
- Ein- und Ausgabe, Dateiformat, Zeichencodierung, Fehlerverhalten und Seiteneffekte dokumentieren. Kein produktives Schreiben als Default.
- CLI-Skripte bei Erfolg mit Exitcode 0, bei Fehlern mit einem passenden von 0 verschiedenen Exitcode beenden; Diagnose ohne sensible Inhalte ausgeben.

### Netzwerk, Dateien und Secrets

- Secrets aus freigegebenem Secret Store oder vorgesehenem Laufzeitmechanismus beziehen. Keine eingebetteten Werte, ungeschützten Debug-Dumps oder Tokens als Kommandozeilenargumente.
- Bei HTTP explizite Timeouts, TLS-Verifikation und erwartete Antworttypen berücksichtigen. Pagination und Rate Limits vertragstreu behandeln.
- Ziel-URL und Schema validieren. Credential-tragende Requests nicht ungeprüft über Redirects an andere Origins weiterreichen. Proxy-/Unternehmensvorgaben beachten.
- Für Schreibzugriffe vorher einen echten Vorschau-/Dry-Run-Weg vorsehen, wenn sinnvoll. Dry Run darf nicht intern dieselbe Schreiboperation ausführen.
- Ausgabedateien nicht stillschweigend überschreiben. Bei Änderungen bestehender Dateien Backup-/Konfliktstrategie und gegebenenfalls atomaren Austausch auf demselben Dateisystem verwenden.
- Pfade und Benutzereingaben validieren. Für externe Programme Argumentlisten statt Shell-Interpolation nutzen; keine fremden Payloads als Code ausführen.

### Kleinster aussagekräftiger Check

Für eine Transformation synthetische Eingabe und exakt erwartete Ausgabe vergleichen; ungültige Eingaben und Präzisionsgrenzen mitprüfen. Bei Netzwerkcode lokal simulierbare Fehler wie Timeout, 401/403, 429, ungültiges JSON, Paging und Redirect-Verhalten je nach Aufgabe prüfen. Testdaten enthalten keine realen SAP-Nutzdaten.

Ein Syntaxcheck allein beweist keine fachliche Korrektheit. Ein lokaler Test ohne SAP-Zugang beweist keinen erfolgreichen SAP-API-Aufruf. Testbefehle nur dann als erfolgreich melden, wenn sie tatsächlich ausgeführt wurden.

## 5. Weitere SAP-Stacks

- **CAP/Cloud SDK:** vorhandene Runtime und SDK-Version prüfen; CDS und Standard-Handler bevorzugen, eigene Handler auf Autorisierung und Transaktionsgrenzen prüfen.
- **SAPUI5/Fiori:** unterstützte UI5-Version, i18n, Eingabevalidierung, Zugänglichkeit und Berechtigungen beachten.
- **ABAP Cloud:** freigegebene Objekte und Extension Points prüfen; On-Stack oder Side-by-Side anhand der tatsächlichen Architekturvorgaben wählen.
- **Build Process Automation / Cloud ALM / Alert Notification:** konkrete API- und Eventverträge prüfen; Statusmeldung nicht mit fachlichem Abschluss verwechseln.
- **Market Rates / Bring Your Own Rates:** dokumentierten Schnittstellenvertrag, Notierung, Einheiten, Skalierung, Kursdatum und Rundung prüfen. Keine plausibel erfundenen Marktdaten oder unbestätigten SAP-Dateiformate liefern.

## 6. Fertig bedeutet geprüft

Nach jeder Implementierung knapp angeben:

```text
Geändert: Dateien, Verhalten, bewusst unveränderte Bereiche.
Geprüft: tatsächlich ausgeführte Befehle und beobachtete Ergebnisse.
Nicht geprüft: fehlende Runtime, SAP-API-/DEV-Test oder fachliche Abnahme.
Deployment: nicht erfolgt oder ausdrücklich freigegebenes Ziel.
Offen: konkreter nächster Test und erforderliche Freigabe/Zuständigkeit.
```

Vollständigen, zusammenhängenden Code liefern; notwendige Bestandteile nicht mit Auslassungspunkten ersetzen. Synthetische Platzhalter eindeutig kennzeichnen. Sicherheitsmaßnahmen, Validierung und Schutz vor Datenverlust niemals für einen kürzeren Patch entfernen.

## Offizielle Fundstellen

Öffentliche SAP-Dokumentationsquellen; am 2026-12-02 inhaltlich abgerufen:

- [Define a Local Script Step: Runtime-Zuordnung und XML-Sicherheit](https://github.com/SAP-docs/btp-integration-suite/blob/main/docs/ci/Development/define-a-local-script-step-03b32eb.md)
- [Use Scripting Appropriately: Einsatz und Wartbarkeit von Skripten](https://github.com/SAP-docs/btp-integration-suite/blob/main/docs/ci/Development/use-scripting-appropriately-d4dc13c.md)
- [Using Script API Methods in Groovy Scripts: API-Definition für lokale Entwicklung](https://github.com/SAP-docs/btp-integration-suite/blob/main/docs/ci/Development/using-script-api-methods-in-groovy-scripts-062f7a7.md)
- [Integration-Design-Guidelines: unter anderem MPL, JSON und Speicherverhalten](https://help.sap.com/doc/978cdb2059244c10b55a8bd916484a63/CLOUD/en-US/b98a7caa6c871014bc6ce3c22a1e81b1.html)

Diese Quellen stützen die genannten SAP-spezifischen Hinweise. Die übrigen Punkte sind Arbeits- und Qualitätsregeln dieser Sammlung, keine Behauptung eines erfolgreichen Laufzeittests. Keine mitgelieferten SAP-Skripte, kein SAP-Systemzugriff und kein Deployment Bestandteil dieser Dokumentation.
