# UKB OS 2.0 Clinical Edition
GitHub Pages: Inhalt dieses ZIP direkt in den Repository-Root laden, Settings → Pages → Deploy from a branch → main / root. Keine Build-Schritte. Lokal index.html öffnen.

## Funktionsumfang
Weiterentwicklung der lokalen Version 1.0, gleicher localStorage-Schlüssel zur Übernahme lokaler Daten auf derselben Origin. Dashboard mit Abteilungsansichten, echten lokalen Kennzahlen, Diagrammen (7/30 Tage, Tooltip), direkter Auswahl von Patienten/Kostenträgern/Mitarbeitern, Suche, Formularen, Startmenü, Taskleiste, Fensterbewegung, Vollbild, Ansichtssperre, Hell/Dunkel. Alle bisherigen Module bleiben enthalten; Dienstpostfach fehlt bewusst. PDF über Browserdruck. Abteilungsansichten sind keine Berechtigungen. Ansichtssperre ist kein Sicherheitsmechanismus. Nur fiktive RP-Daten verwenden.

## API-Vorbereitung
api.js ist ein noch nicht eingebundener HTTPS-Client für ein künftiges Backend. Bot 3.4.4 bleibt unverändert. Geplante Endpunkte: GET /api/v1/session, GET /api/v1/patients, GET /api/v1/dashboard, POST /api/v1/treatments, GET /api/v1/groups, GET /api/v1/bills. Backend muss Discord OAuth2 serverseitig durchführen, Rollen bei jeder Anfrage prüfen, CORS auf die konkrete Pages-Origin begrenzen, CSRF-Schutz und sichere Sitzungen implementieren. Datenbankzugriffe und Transaktionen müssen mit dem Bot abgestimmt werden. Keine SQLite-Datei, Tokens oder echten Patientendaten auf GitHub laden. Kein Live-Abgleich implementiert.

## Grenzen
Ein Anwendungsfenster, kein echtes Multiwindow/Snap-Layout. Kein echter Discord-Login, kein PDF-Viewer, keine serverseitigen Benachrichtigungen, keine Soundeffekte oder frei verschiebbaren Widgets. Dashboard zeigt nur lokal vorhandene Daten; Betten gesamt statt unbelegter Betten. Die generischen Verwaltungsmodule sind keine vollständige Nachbildung aller Bot-Workflows.

## Version 2.5 – Ultimate Clinical Edition
Alle bisherigen Dateien und der lokale Speicherschlüssel bleiben erhalten. Neue Module: Notaufnahme, RP-Vitalwerte, Apotheke, Labor, OP, Raum-/Bettenplan, Fuhrpark, Kalender, Dienstplan, Gehälter, Archiv, RP-Unterschriften, Statistiken, Aktivitätsprotokoll, Sicherheitscenter, Dienstausweise und lokaler PDF-Viewer. Raumplan ist eine dynamische Kachelansicht, kein maßstabsgerechter Bauplan. Vitalgrafiken sind reine Animationen, keine Messdaten. Zweitfenster sind Leseansichten; Hauptfenster bleibt editierbar. Snap links/rechts über Titelleiste. Alt+S Start, Alt+L Sperre. Lokale automatische Sperre im Sicherheitscenter. Keine echte Authentifizierung, kein manipulationssicheres Audit, keine rechtsgültigen Signaturen. Keine Bot-Synchronisierung. Nur fiktive RP-Daten. Browser-End-to-End-Test ausstehend. Virtuelle Desktops, Systemtöne, echte Benachrichtigungszentrale und vollständige medizinische Workflows sind nicht implementiert.

## 2.5.1 – UI Polish
Fenstersteuerungen sind rechts gruppiert, auch in zusätzlichen Lesefenstern. Tabellen scrollen horizontal; auf Smartphones wird die Navigation horizontal angeordnet. Bestehender lokaler Datenschlüssel bleibt unverändert. Alle Dateien ersetzen und Strg+F5 drücken. Vorher Daten über Einstellungen exportieren. JavaScript-Syntax geprüft; Browserprüfung durch lokale Browser-Zugriffsbeschränkung nicht möglich.
