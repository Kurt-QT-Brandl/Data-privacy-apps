# Prüfungstrainer

## Datenschutzerklärung

**Stand: 9. Dezember 2026**

Dieses Dokument ist veröffentlicht unter [github.com/Kurt-QT-Brandl/Data-privacy-apps/Pruefungstrainer/datenschutz-DE.md](https://github.com/Kurt-QT-Brandl/Data-privacy-apps/blob/main/Pruefungstrainer/datenschutz-DE.md). Eine englische Fassung finden Sie unter [dataprivacy.md](https://github.com/Kurt-QT-Brandl/Data-privacy-apps/blob/main/Pruefungstrainer/dataprivacy.md).

Diese Datenschutzerklärung beschreibt, wie die Android-App **Prüfungstrainer** (Paketname `com.curtisapps.testexam`, im Folgenden "die App") mit Daten umgeht. Sie orientiert sich an den Anforderungen der Google-Play-Richtlinie ["Nutzerdaten"](https://support.google.com/googleplay/android-developer/answer/9859455?hl=de) sowie den zugehörigen Richtlinienthemen der Google Play Console.

## 1. Verantwortlicher

Verantwortlich für diese App im Sinne der Datenschutz-Grundverordnung (DSGVO) ist:

**Curtis Apps**
E-Mail: [curtis.qt.apps@gmail.com](mailto:curtis.qt.apps@gmail.com)

Bei Fragen, Anliegen oder Anträgen zum Datenschutz wenden Sie sich bitte an die oben genannte E-Mail-Adresse.

## 2. Zusammenfassung (Kurzfassung)

Der Prüfungstrainer ist eine **lokale, offline funktionierende Lern-App** zum Üben von Multiple-Choice-Prüfungen. Kurz zusammengefasst:

- Die App fordert **keine `INTERNET`-Berechtigung** an. Sie ist technisch nicht in der Lage, Daten an das Internet, an den Entwickler oder an irgendeinen Server zu senden, da Android für jeglichen Netzwerkzugriff diese Berechtigung zwingend voraussetzt und sie im Manifest der App nicht vorhanden ist.
- Es gibt **kein Benutzerkonto, keine Registrierung und keinen Login**.
- Die App enthält **keine Werbung**, **keine Analyse-SDKs**, **keine Absturzberichts-SDKs** (Crash-Reporting) und **keine Tracking- oder Marketing-Bibliotheken** von Drittanbietern.
- Sämtliche Daten (Prüfungskataloge, Fragen, Wissensbanken, Prüfungsergebnisse, Lernfortschritt, Einstellungen) werden **ausschließlich lokal auf Ihrem Gerät** in einer lokalen Datenbank gespeichert.
- Die App liest nur Dateien, die **Sie selbst** über die Dateiauswahl von Android zum Import auswählen. Sie hat keinen allgemeinen Zugriff auf Ihren Gerätespeicher.
- Die App wird über Google Play vertrieben. Google erhebt dabei eigenständig bestimmte begrenzte technische Diagnosedaten gemäß seiner eigenen Datenschutzerklärung (siehe Abschnitt 8).

## 3. Lokal auf Ihrem Gerät gespeicherte Daten

Der Prüfungstrainer verwendet eine lokale Datenbank (Room/SQLite) sowie lokale App-Einstellungen (Android SharedPreferences), die im privaten Speicherbereich der App auf Ihrem Gerät abgelegt werden. Dazu gehören:

- **Prüfungskataloge**: Name sowie die Prüfungseinstellungen je Katalog (Anzahl der Fragen, Zeitlimit, Bestehensgrenze in Prozent)
- **Fragen**: Fragetext, Antwortoptionen, richtige Antwort, Erklärung und Themengebiet, wie sie aus Ihren importierten Dateien übernommen wurden
- **Wissensbanken**: von Ihnen importierte oder in der App bearbeitete Wissenseinträge, die bei falschen Antworten als Rückmeldung angezeigt werden
- **Prüfungsverlauf und Lernfortschritt**: gestartete und abgeschlossene Prüfungen, Ihre gegebenen Antworten, Ergebnisse und Zeitpunkte sowie die Anzahl korrekter Antworten je Frage
- **App-Einstellungen**: das gewählte Design (Dunkel, Hell oder wie System)

Keine dieser Daten wird von der App selbst irgendwohin übertragen. Sie existieren ausschließlich im lokalen Speicher der App auf Ihrem Gerät, bis Sie sie löschen (über die Lösch- und Zurücksetzen-Funktionen in der App, über das Löschen des App-Speichers in den Android-Systemeinstellungen oder durch Deinstallation der App).

### Android-Systemsicherung (Backup)

Wie bei den meisten Android-Apps können die lokale Datenbank und die Einstellungen des Prüfungstrainers durch das in Android integrierte **Auto-Backup/Cloud-Backup-System** gesichert werden. Sofern auf Ihrem Gerät aktiviert, kann dieses die Daten in **Ihrem eigenen Google-Konto** (Google Drive) sichern, damit sie bei einer Neuinstallation oder auf einem neuen Gerät wiederhergestellt werden können. Dieser Sicherungsvorgang wird vom Android-Betriebssystem und von Google durchgeführt, nicht vom Entwickler der App; der Entwickler hat keinen Zugriff auf diese Sicherungen. Sie können dies in den System-Sicherungseinstellungen Ihres Geräts deaktivieren. Der Umgang von Google mit solchen Sicherungen unterliegt der [Datenschutzerklärung von Google](https://policies.google.com/privacy?hl=de).

## 4. Import von Fragen und Wissensbanken

- Sie können Fragen aus CSV-Dateien und Wissensbanken aus Markdown-Dateien importieren. Die Datei wählen Sie selbst über die **Dateiauswahl des Android-Systems** (Storage Access Framework) aus. Die App erhält dabei nur Lesezugriff auf genau diese eine Datei.
- Die Datei wird lokal von der App gelesen, ihr Inhalt in die lokale Datenbank übernommen und nirgendwohin hochgeladen.
- Die App enthält einen mitgelieferten Beispielkatalog, der ebenfalls lokal geladen wird.

## 5. App-Berechtigungen und ihr Zweck

Die App fordert **keine** Berechtigungen an, die Ihre Daten oder Ihr Gerät betreffen: keinen Internetzugriff, keinen Speicherzugriff, keinen Zugriff auf Kontakte, Kamera, Mikrofon, Standort, SMS oder Anrufprotokolle.

| Berechtigung | Zweck |
|---|---|
| `com.curtisapps.testexam.DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION` | Wird automatisch von der Android-Bibliothek AndroidX eingetragen. Sie ist nur für die App selbst nutzbar und verhindert, dass andere Apps interne Nachrichten der App empfangen. Sie gewährt keinen Zugriff auf Daten oder Funktionen Ihres Geräts. |

## 6. Werbung, Analyse und Drittanbieter-SDKs

Der Prüfungstrainer enthält **keine Werbe-SDKs**, **keine Analyse-/Telemetrie-SDKs** (z. B. keine Firebase Analytics, kein Google Analytics), **keine Absturzberichts-SDKs** (z. B. keine Crashlytics) und **keine Social-Media- oder Marketing-SDKs**. Die App verwendet ausschließlich Android-Standardbibliotheken (AndroidX, Jetpack Compose, Room, Kotlin Coroutines), die keine Daten an Dritte übertragen.

Wir verkaufen, vermieten oder handeln nicht mit Ihren personenbezogenen Daten, da wir diese von vornherein zu keinem Zeitpunkt erhalten.

## 7. Datenschutz für Kinder

Der Prüfungstrainer ist ein allgemeines Lernwerkzeug zur Prüfungsvorbereitung und richtet sich nicht gezielt an Kinder. Es werden wissentlich keine personenbezogenen Daten von Kindern erhoben. Da die App auf Seiten des Entwicklers grundsätzlich keine Daten sammelt, existieren serverseitig auch keinerlei Daten – weder von Kindern noch von anderen Nutzern –, über die der Entwickler verfügen könnte.

## 8. Vertrieb über Google Play

Die App wird über den Google Play Store vertrieben. Google erhebt im Zusammenhang mit dem Vertrieb und Betrieb des Play Stores eigenständig bestimmte begrenzte technische Informationen (z. B. Installations-/Deinstallationszahlen, grundlegende Gerätekompatibilitätsdaten und – über das in Android integrierte Play-Vitals-System – automatisch erzeugte Absturz-/ANR-Diagnoseberichte ("App reagiert nicht")). Diese Erhebung erfolgt durch Google als Betreiber des Stores, unabhängig von jeglichem vom Entwickler hinzugefügtem Code, und unterliegt der [Datenschutzerklärung von Google](https://policies.google.com/privacy?hl=de) sowie dem Rahmenwerk ["Datensicherheit" von Google Play](https://support.google.com/googleplay/answer/11416267?hl=de), nicht dieser Datenschutzerklärung.

## 9. Ihre Rechte

Da der Prüfungstrainer Ihre personenbezogenen Daten nicht an den Entwickler oder einen Server überträgt, verfügt der Entwickler über keine Kopie Ihrer Daten, gegenüber der Auskunfts-, Berichtigungs-, Löschungs-, Einschränkungs- oder Übertragbarkeitsansprüche geltend gemacht werden könnten – all Ihre Daten befinden sich ausschließlich auf Ihrem Gerät, jederzeit unter Ihrer eigenen Kontrolle. In der Praxis üben Sie diese Rechte selbst aus, direkt in der App oder in den Geräteeinstellungen:

- **Auskunft** (Art. 15 DSGVO): Alle gespeicherten Kataloge, Fragen, Wissenseinträge, Ergebnisse und Ihr Lernfortschritt sind in der App einsehbar. Die importierten Fragen und Wissensbanken stammen aus Ihren eigenen Dateien, die Ihnen weiterhin vorliegen.
- **Berichtigung** (Art. 16 DSGVO): Bearbeiten Sie Katalognamen, Prüfungseinstellungen und Wissenseinträge direkt in der App oder importieren Sie eine korrigierte Datei erneut.
- **Löschung** (Art. 17 DSGVO): Löschen Sie Kataloge oder setzen Sie den Lernfortschritt in der App zurück, leeren Sie den App-Speicher über Android-Einstellungen → Apps → Prüfungstrainer → Speicher → Daten löschen, oder deinstallieren Sie die App.
- **Widerspruch/Einschränkung** (Art. 18, 21 DSGVO): Beenden Sie einfach jederzeit die Nutzung der App oder einzelner Funktionen.

Sollten Sie der Ansicht sein, dass Ihre Datenschutzrechte im Zusammenhang mit dieser App beeinträchtigt wurden, können Sie sich an den Entwickler über die in Abschnitt 1 genannte E-Mail-Adresse wenden oder eine Beschwerde bei der für Sie zuständigen Datenschutz-Aufsichtsbehörde einreichen (in Deutschland z. B. bei der/dem Landesbeauftragten für Datenschutz Ihres Bundeslandes).

## 10. Datensicherheit

Da Ihre Daten Ihr Gerät nicht verlassen, liegt die wichtigste Schutzmaßnahme in der Sicherheit Ihres eigenen Geräts und Betriebssystems sowie im App-Sandboxing von Android, das den privaten Speicher des Prüfungstrainers ohne Root-Zugriff vor anderen Apps schützt. Wir empfehlen, Ihr Gerät mit einer Bildschirmsperre zu schützen und das Betriebssystem stets aktuell zu halten.

## 11. Änderungen dieser Datenschutzerklärung

Diese Datenschutzerklärung kann von Zeit zu Zeit aktualisiert werden, etwa wenn neue Funktionen hinzugefügt werden, die den Umgang mit Daten verändern. Das Datum "Stand" am Anfang dieses Dokuments zeigt die letzte Aktualisierung an. Die fortgesetzte Nutzung der App nach Inkrafttreten von Änderungen gilt als Zustimmung zur aktualisierten Fassung.

## 12. Kontakt

Fragen zu dieser Datenschutzerklärung oder zum Umgang der App mit Daten richten Sie bitte an: **[curtis.qt.apps@gmail.com](mailto:curtis.qt.apps@gmail.com)**
