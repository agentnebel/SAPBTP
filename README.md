# SAP BTP: Arbeitsanweisungen für KI-Agenten

Deutschsprachige Unterstützung für die tägliche Arbeit als SAP BTP Consultant und Administrator sowie für KI-gestützte Entwicklung mit Groovy, Python und angrenzenden SAP-Technologien.

Redaktioneller Stand: 2026-12-02. Dieses Datum ist kein Nachweis einer Prüfung gegen deinen Tenant.

## Einstieg

- [AGENTS.md](AGENTS.md): zentrale Arbeitsregeln, Quellen, Datenschutz und Freigabegrenzen.
- [BTP-OPERATIONS.md](BTP-OPERATIONS.md): Betrieb, Identitäten, Connectivity, Monitoring und Transporte.
- [DEVELOPMENT.md](DEVELOPMENT.md): Entwicklung, Cloud Integration/Groovy, Python und Testanforderungen.

Die Dateien sind Anweisungen und Checklisten, keine ausführbare Automatisierung. Sie benötigen weder SAP-Zugangsdaten noch eine Installation. Es werden keine produktiven Endpunkte, Service Keys oder Unternehmenskonfigurationen mitgeliefert.

## In einem KI-Werkzeug verwenden

### Coding-Agent im Repository

Repository klonen oder die benötigten Dateien in den freigegebenen Projektkontext übernehmen. Prüfen, ob das Werkzeug `AGENTS.md` unterstützt, welchen Geltungsbereich es dafür verwendet und ob es die Datei tatsächlich gelesen hat. Fachmodule werden nicht bei jedem Werkzeug automatisch nachgeladen.

Geeigneter erster Auftrag:

```text
Lies AGENTS.md und für diese Aufgabe zusätzlich BTP-OPERATIONS.md
oder DEVELOPMENT.md. Nenne die tatsächlich gelesenen Dateien.
Arbeite nur innerhalb des beschriebenen Auftrags und der Freigabegrenzen.
```

Vorhandene Projektregeln nicht ungeprüft überschreiben. Diese Sammlung erteilt keine Berechtigung für Systemzugriffe oder Deployments.

### Chat, Projektwissen oder Custom Assistant

Dateien als Kontext hochladen oder ihren Inhalt in den dafür vorgesehenen Anweisungsbereich übernehmen. Bei Längenbegrenzungen zuerst `AGENTS.md`, dann das passende Fachmodul verwenden. Ein GitHub-Link allein garantiert weder das Laden des Inhalts noch dessen laufende Aktualisierung.

## Ein sinnvoller Aufgabenbrief

Nur die für die Aufgabe nötigen Angaben ausfüllen. Synthetische Daten statt realer Unternehmenswerte verwenden.

```text
Ziel und fachliches Erfolgskriterium:
SAP-Produkt und betroffener Service:
Umgebung: DEV / TEST / PROD; Laufzeit soweit bekannt:
Vorhandener Code, Konfiguration oder anonymisierte Fehlermeldung:
Beobachtetes Verhalten und Zeitpunkt mit Zeitzone:
Erlaubter Umfang: Analyse / lokaler Test / freigegebene Änderung:
Grenzen, insbesondere keine Schreibzugriffe oder kein Deployment:
```

### Drei typische Aufträge

- **Incident:** „Analysiere den anonymisierten Fehler. Trenne Evidenz und Hypothesen. Gib zunächst den kleinsten sicheren Lesetest mit erwarteter Beobachtung an. Keine Konfigurationsänderung.“
- **Groovy/Python:** „Prüfe zuerst vorhandenen Code und Runtime. Nutze Standardfunktionen vor zusätzlichem Code. Liefere den kleinsten vollständigen Patch, einen ausführbaren Check und den tatsächlichen Teststatus. Kein Deployment.“
- **Administration:** „Erstelle einen Änderungsentwurf mit betroffenem Ziel, minimalen Berechtigungen, Auswirkungen, Rückfallweg und technischer sowie fachlicher Verifikation. Noch nichts anwenden.“

## Quellen und Pflege

Maßgeblich sind die zum konkreten Produkt, API-Vertrag und Release passenden offiziellen Quellen:

- [SAP Help Portal](https://help.sap.com/)
- [SAP Discovery Center](https://discovery-center.cloud.sap/)
- [SAP Business Accelerator Hub](https://api.sap.com/)
- [SAP for Me](https://me.sap.com/): SAP Notes und Support-Inhalte, teilweise zugangsbeschränkt.
- [SAP-Dokumentation auf GitHub](https://github.com/SAP-docs)

Konkrete technische Fundstellen stehen in den Fachmodulen. SAP Community und Drittanbieterbeiträge dienen als Ergänzung, nicht als Ersatz für den passenden offiziellen Vertrag.

Bei Änderungen an Anweisungen prüfen: Bleibt die Freigabegrenze eindeutig? Sind Links und Beispiele korrekt? Ist eine Versionsannahme belegt? Steht ein tatsächlicher Test hinter einer Erfolgsaussage? Unternehmensspezifische Ergänzungen getrennt und nicht öffentlich halten.

## Prüfstatus und Grenzen

Die Sammlung beschreibt Arbeitsregeln. Sie bestätigt keine Berechtigung, Konfiguration, Serviceverfügbarkeit oder erfolgreiche Verarbeitung in einem SAP-System. Es werden bewusst keine generischen SAP-Deployments oder ungeprüften Groovy-/Python-Beispielskripte mitgeliefert. Konkreter Code entsteht passend zur tatsächlichen Aufgabe und muss dort getestet werden.

## Lizenzstatus

Es wurde noch keine Open-Source-Lizenz festgelegt. Die öffentliche Sichtbarkeit ist keine pauschale Nutzungslizenz. Eine Lizenz kann der Rechteinhaber separat ergänzen. SAP-Produktnamen dienen der fachlichen Einordnung; dies ist keine offizielle SAP-Dokumentation.
