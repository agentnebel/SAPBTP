# SAP BTP: Betrieb und Administration

Zusätzlich zu [AGENTS.md](AGENTS.md) verwenden. Redaktioneller Stand: 2026-12-02. Checklisten sind keine Freigabe zur Ausführung und keine tenantbezogene Betriebsprüfung.

## 1. Zielkontext vor dem ersten Zugriff

Nur die für die Aufgabe relevanten Ebenen feststellen:

- SAP-Produkt, Service und betroffene Umgebung: DEV, TEST oder PROD.
- Global Account/Subaccount und Region, soweit für die Aktion erforderlich.
- Runtime: Cloud Foundry, Kyma oder vorhandener Neo-Kontext; nicht aus dem Namen einer Instanz ableiten.
- Bei Cloud Foundry: API-Ziel, Org und Space. Bei Kyma: Clusterkontext und Namespace.
- Identität, erlaubter Zugriff und technische sowie fachliche Erfolgsbedingung.

Kontext vor Änderungen, Kontextwechseln und nach längeren Unterbrechungen erneut prüfen. Nicht vor jedem identischen Lesebefehl alle Angaben erneut abfragen. Ausgabe interner Kennungen nur im freigegebenen Arbeitskontext verwenden.

### Werkzeug passend zur Verwaltungsebene wählen

- **`btp` CLI:** BTP-Kontomodell und unterstützte Plattformverwaltung. Verfügbaren Befehl, CLI-Version und Ziel mit der passenden Dokumentation prüfen.
- **`cf` CLI:** Cloud-Foundry-Kontext, Anwendungen und dort verwaltete Ressourcen. Ein korrektes BTP-Subaccount-Ziel ersetzt keine Prüfung von Org und Space.
- **`kubectl`:** Kubernetes-Ressourcen im freigegebenen Kyma-Cluster. Aktuellen Kontext und Namespace vor einer Änderung prüfen; einen lokalen Default nicht ungeprüft verwenden.
- **Produktspezifische APIs/Cockpits:** Cloud Integration, API Management, HANA Cloud und andere Services nach deren eigenem Vertrag. Ein `cf`-Login beweist keine Berechtigung für diese APIs.

CLI-Optionen und Menüpfade nicht aus dem Gedächtnis als garantiert ausgeben. Vor Nutzung installierte Version, Hilfe und aktuelle Dokumentation prüfen. Keine echten Zugangsdaten in Kommandozeilen oder exportierte Postman-Sammlungen schreiben.

## 2. Identität und Berechtigungen

Bei Zugriffsfehlern die Schichten einzeln prüfen:

1. **Identität und Anmeldung:** richtiger Identity Provider, Benutzer oder technischer Client; richtiger Tenant und freigegebener Authentifizierungsweg.
2. **Provisioning:** prüfe bei Bedarf IPS-Quelle, Ziel, Zuordnung und Jobstatus. Erfolgreiches Provisioning ist noch kein Nachweis von Anwendungsrechten.
3. **Trust und Token:** passender Issuer, Audience, Grant Type, Scopes und gegebenenfalls Rollen-Claims. IAS, IPS und XSUAA haben unterschiedliche Aufgaben; nicht als austauschbare Komponenten behandeln.
4. **Autorisierung:** passende Role Collections, Rollenzuordnungen und servicebezogene Rechte. Gruppennamen allein beweisen keine wirksame Berechtigung.
5. **Geschäftszugriff:** Ergebnis eines kleinen freigegebenen API-Lesetests und Zugriff auf das tatsächlich benötigte Objekt.

401 und 403 sind Diagnosehinweise, keine eindeutige Ursachenbestimmung. Token nicht an öffentliche Decoder senden. Falls Claim-Prüfung zulässig ist, lokal und ohne Ausgabe vertraulicher Werte arbeiten.

Vor Wiederverwendung oder Erzeugung eines Service Keys den Service, Plan und die Rechte der Instanz prüfen. Ein zusätzlicher Key erweitert die Instanzrechte nicht automatisch. Monitoring- und Administrationsclients getrennt halten.

## 3. Destinations, Connectivity und Cloud Connector

Den tatsächlichen Pfad zeichnen, zum Beispiel: Aufrufer → Destination → Connectivity/Cloud Connector, falls erforderlich → Backend. Cloud-to-Cloud nicht ohne Grund durch einen On-Premise-Pfad führen.

- Richtigen Destination-Scope, Ziel, Proxy Type und dokumentierten Authentifizierungstyp prüfen.
- Token-Endpunkt, Grant Type, Scopes, Audience und Trust aus dem konkreten Servicevertrag ableiten, nicht aus einem anderen Beispiel übernehmen.
- Bei On-Premise-Zugriff: Zuordnung zum richtigen Subaccount, virtueller gegenüber internem Host, Ressourcenfreigaben, Erreichbarkeit und gegebenenfalls Location ID prüfen.
- Bei Principal Propagation die Identitätskette, Vertrauensbeziehungen, Zertifikate und Backend-Zuordnung getrennt prüfen. Ein erreichbarer Tunnel beweist keine funktionierende Benutzerweitergabe.
- DNS, Netzwerk, Proxy, TLS und Backend-Autorisierung schichtweise eingrenzen. Kein Abschalten der Zertifikatsprüfung als Lösung.
- Ein erfolgreicher Connection Check ist kein vollständiger Nachweis für die echte API-Methode, deren Berechtigungen oder fachliche Verarbeitung.

## 4. Integration Suite und Incidents

- Betroffenes Artefakt, Version, Deploymentzeit, Zeitfenster und freigegebene Korrelationskennung feststellen.
- Deploymentzustand, Message Processing Log (MPL), Sender, Verarbeitungsschritte und Receiver getrennt untersuchen.
- Technische gegenüber fachlichen Fehlern unterscheiden. Bei „Completed“ fachliche Ablehnung, Quarantäne oder fehlende Speicherung im Ziel nicht ausschließen.
- Exception Subprocess und End-Events prüfen: Fehler nicht unbeabsichtigt als normalen Abschluss behandeln.
- Nur erforderliche Metadaten erfassen. Trace und MPL-Payload-Attachments nicht dauerhaft oder flächendeckend aktivieren; falls freigegeben, Umfang und Dauer begrenzen, Daten schützen und anschließend zurücksetzen.
- Bei Queues/Events Backlog, Verarbeitung, Wiederzustellung und gegebenenfalls Dead-Letter-Behandlung passend zum tatsächlichen Produkt prüfen.
- Vor Wiederholung einer Nachricht feststellen, ob im Ziel bereits ein Seiteneffekt eingetreten ist. Keine blinden Wiederholungen nicht-idempotenter Schreiboperationen.
- Nach Korrektur denselben relevanten Test mit fachlichem Zielnachweis durchführen. Mehrfachverarbeitung und Reihenfolge mitprüfen, soweit für den Fall relevant.

## 5. Monitoring und Benachrichtigungen

Für Cloud ALM, Alert Notification oder produktspezifisches Monitoring zunächst Hersteller, Service, Eventquelle, Empfänger und benötigtes Ereignis bestimmen.

- Eventnamen und Payload-Felder exakt aus der passenden Dokumentation übernehmen. Keine Eventtypen erfinden.
- Bei SAP Alert Notification Quelle, Condition, Subscription und Action getrennt prüfen. Eine Condition allein liefert keine Nachricht.
- Aktivierung, Empfängerbestätigung und gegebenenfalls Unternehmens-Quarantäne prüfen; „Action aktiv“ ist noch kein Zustellnachweis.
- Ein Testevent muss die tatsächlichen Bedingungen erfüllen. Ein Beispiel mit Platzhaltern ist kein echtes Betriebsereignis.
- Positivtest und Nicht-Treffer-Test durchführen. Event erzeugt, Bedingung getroffen, Aktion ausgeführt und Nachricht empfangen getrennt bewerten.
- Wiederholungen, Schwellwerte, Deduplizierung und Eskalation passend zum konkreten Dienst prüfen. Kein Polling ergänzen, wenn ein geeigneter unterstützter Ereignisweg die Aufgabe bereits löst.

## 6. Zertifikate, Secrets und Rotation

Eine private, freigegebene Bestandsliste führen; niemals die Secret-Werte selbst veröffentlichen:

```text
Objekt/Alias und Verwendungszweck:
Umgebung und verantwortliche Stelle:
Verbraucher und abhängige Integrationen:
Ablaufdatum, sofern vorhanden; sonst Rotationsvorgabe:
Vorwarnzeit und Benachrichtigungskanal:
Geplanter Wechsel, Überlappung und Rückfallweg:
Letzter erfolgreicher Authentifizierungs-/Integrationstest:
```

Keystore-Einträge, Client-Zertifikate, Trust-Zertifikate, OAuth-Clients und Service Keys nach ihren tatsächlichen Lebenszyklen behandeln. Nicht jedes Secret besitzt ein eingebautes Ablaufdatum.

Vor Rotation Verbraucher, Zertifikatskette, Alias-/Trust-Abhängigkeiten und sicheren Wechselweg prüfen. Wenn unterstützt, neue und alte Zugangsdaten kontrolliert überlappen lassen, Verbraucher umstellen, End-to-End testen und alte Zugangsdaten erst danach nach Vorgabe widerrufen. Kein Secret erzeugen oder löschen, ohne den Auftrag und die Auswirkungen zu prüfen.

## 7. Transport, Änderungen und Lifecycle

- DEV → TEST → PROD als kontrollierten Weg verwenden. Unterstützten Transportmechanismus je Artefakt und Landschaft bestimmen; Cloud Transport Management, Content Agent oder CTS+ nicht pauschal als austauschbar voraussetzen.
- Voraussetzungen, unterstützte Inhaltstypen, Routen, Ziele und Berechtigungen anhand der Dokumentation prüfen.
- Versionierten Quellstand, Artefaktversion, Abhängigkeiten, Review und Testbelege festhalten. Externe Parameter und Zielkonfigurationen pro Umgebung getrennt prüfen.
- Secrets nicht mit Entwicklungsartefakten transportieren. Zielseitige Bindungen, Credentials, Zertifikate und Konfigurationen gesondert nach dem unterstützten Produktverfahren verwalten.
- Vor PROD Freigabe, Wartungsfenster, Auswirkungen, fachliche Abnahme und Rückfallweg prüfen. Keine Direktkorrektur als normalen Entwicklungsweg verwenden.
- Nach Import/Deployment Zielartefakt und aktive Konfiguration zurücklesen, Smoke-Test ausführen und fachliche Wirkung nachweisen.
- Code-Rollback, Konfigurations-Rollback und Datenkorrektur unterscheiden. Datenverluste, versandte Nachrichten oder gebuchte Geschäftsvorgänge werden nicht allein durch ein Re-Deployment zurückgenommen.
- Release-/Wartungsankündigungen und Änderungen an APIs oder Runtimes für die tatsächlich eingesetzten Produkte verfolgen. HANA Cloud nicht mit der SPS-/Revisionslogik einer On-Premise-HANA verwechseln.

## 8. Kurzer Änderungsbeleg

```text
Auftrag/Freigabe und Zeitpunkt:
Exaktes Ziel im privaten Betriebsprotokoll:
Ausgangszustand und betroffene Abhängigkeiten:
Änderung und verantwortliche Person:
Technischer Test und tatsächliches Ergebnis:
Fachlicher Zielnachweis:
Rückfallweg; bereits irreversible Wirkungen:
Offene Punkte und nächste Zuständigkeit:
```

Keine Rohpayloads oder Secrets in diesen Beleg aufnehmen. Bei fehlendem Zugriff den Prüfpunkt als offen kennzeichnen, nicht als erfolgreich.

## Offizielle Fundstellen

- [BTP-Kontomodell und CLI-Einordnung](https://help.sap.com/docs/btp/sap-business-technology-platform/setting-up-global-account-via-command-line)
- [Cloud-Integration-Dokumentation, öffentliches SAP-Quellrepository](https://github.com/SAP-docs/btp-integration-suite/tree/main/docs/ci)
- [Cloud Transport Management: Feature Scope Description](https://help.sap.com/doc/b5430836c20d4bd8a975cb4d48b4e7a5/Cloud/en-US/Transport_Management_FSD.pdf)
- [SAP BTP Connectivity](https://help.sap.com/docs/connectivity)
- [SAP Cloud Identity Services](https://help.sap.com/docs/cloud-identity-services)
- [SAP Alert Notification service for SAP BTP](https://help.sap.com/docs/alert-notification)

Dies sind Quellen für die jeweilige Produktprüfung, keine Behauptung, dass alle dort beschriebenen Funktionen in jedem Tenant verfügbar sind. Exakte Befehle, Rollen und API-Verträge vor Nutzung aktuell nachschlagen.
