Das folgende Product Backlog zeigt exemplarisch ausgewählte User Stories für das MVP von MoveMate.
Die User Stories leiten sich aus den identifizierten Nutzerbedürfnissen ab und decken die zentralen Kernfunktionen der digitalen Umzugsassistenz ab.
Zu jeder User Story sind Akzeptanzkriterien definiert.

## **US 01 - Onboarding**
Beschreibung:
Als Nutzer*in möchte ich einen klar geführten Onboarding-Prozess durchlaufen, damit MoveMate meinen individuellen Umzug versteht und automatisch eine passende Checkliste erzeugen kann.

Daten, die erfasst werden sollen:
Zielland
Zielstadt
Umzugsdatum
Anzahl der Personen
Alter je Person

Akzeptanzkriterien:

Für jede der oben genannten Angaben existiert ein eigenes, klar beschriftetes Inputfeld.
Die Felder verwenden passende Eingabetypen (z. B. Datum-Feld, Dropdown, Textfeld).
Der Onboarding-Prozess ist als Schritt-für-Schritt-Flow aufgebaut.
Am Ende des Prozesses gibt es einen finalen Button mit der Beschriftung „Jetzt loslegen“.
Nach Klick auf den Button erscheint eine Ladeanimation und der Text:
„Bitte kurz warten. Die App wird gerade personalisiert und eine Checkliste wird für Sie erstellt.“
Nach dem Abschluss des Prozesses wird der/die Nutzer*in automatisch zur Startseite (Dashboard) weitergeleitet.
Die App generiert automatisch eine empfohlene Checkliste auf Basis der eingegebenen Daten.
Alle eingegebenen Informationen werden gespeichert.
Nutzer*innen können alle Onboarding-Daten später über die Profil-/Einstellungen-Seite bearbeiten.

Issue: https://github.com/aidavehapi/MoveMate/issues/1

## **US 02 - Login**
Beschreibung:
Als Nutzer*in
möchte ich mich bequem und sicher in die MoveMate-App einloggen können,
damit ich auf meine gespeicherten Umzugsdaten, meinen Fortschritt und meine persönlichen Einstellungen zugreifen kann.

Akzeptanzkriterien:

Nutzer*in sieht ein Inputfeld: "E-Mail-Adresse"
Nutzer*in sieht ein Inputfeld: "Passwort"
Nutzer*in kann sich mit gültiger E-Mail + Passwort einloggen.
Unter dem Inputfeld gibt es einen klickbaren Link mit dem Text: "Passwort vergessen?"
→ Es erscheint ein Hinweis, wie das Passwort zurückgesetzt werden kann
Darunter einen klickbaren Knopf mit dem Text: "Anmelden"
Bei falschen Eingaben erscheint eine verständliche Fehlermeldung.
Wenn der Login erfolgreich ist und das Onboarding noch nicht abgeschlossen wurde:
→ Start des Onboarding-Prozesses.
Wenn Onboarding bereits abgeschlossen wurde:
→ Weiterleitung zum Dashboard.
Nutzer*in kann sich jederzeit aus der App ausloggen.

Issue: https://github.com/aidavehapi/MoveMate/issues/2

## **US 03 - Registrierung**
Beschreibung:
Als neuer Nutzerin
möchte ich ein eigenes Konto für die MoveMate-App erstellen können,
damit meine Umzugsdaten gespeichert werden und ich später erneut darauf zugreifen kann.

Akzeptanzkriterien:

Die Registrierung soll einfach und verständlich sein und nur die wichtigsten Informationen abfragen.
Nutzer*in sieht ein Inputfeld mit dem Label „E-Mail-Adresse“.
Nutzer*in sieht ein Inputfeld mit dem Label „Passwort erstellen“.
Nutzer*in sieht einen Button mit dem Text „Registrieren“.
Die App prüft, ob die eingegebene E-Mail-Adresse gültig ist.
Die App prüft, ob die E-Mail-Adresse bereits existiert.
→ Falls ja: Fehlermeldung „E-Mail-Adresse bereits vergeben“.
Das Passwort muss Mindestanforderungen erfüllen (z. B. mind. 6 Zeichen).
Bei Fehlern wird eine passende Fehlermeldung angezeigt.
Nach erfolgreicher Registrierung wird der/die Nutzer*in automatisch zur Login-Seite weitergeleitet.

Issue: https://github.com/aidavehapi/MoveMate/issues/3

## **US 04 - Startseite** 
Beschreibung:
Als Nutzer*in
möchte ich auf einer übersichtlichen Startseite alle wichtigen Informationen zu meinem Umzug sehen,
damit ich sofort erkenne, was als Nächstes ansteht und wie weit mein Fortschritt ist.

Akzeptanzkriterien

Ganz oben wird ein persönlicher Begrüßungstext angezeigt, z. B. „Willkommen Aida!“
Direkt darunter wird das Umzugsdatum klar sichtbar dargestellt.
Darunter wird die Route des Umzugs angezeigt, bestehend aus:
Herkunftsort
Zielort
einem klar erkennbaren Pfeil (→) zwischen beiden
einem kleinen Icon (Pin) vor der Ortsangabe.
Der/die Nutzer*in sieht eine runde Fortschrittsanzeige (Kreisdiagramm) mit einem Prozentwert.
Rechts daneben wird in einer separaten Card der nächste Termin angezeigt
Diese Card ist klickbar und führt zur Termin-Detailseite.
Darunter ist eine neue Card, wo der/die Nutzer*in die Überschrift der Checkliste mit dem Standard Default "Umzugscheckliste" sieht
Der/die Nutzer*in kann diesen Titel in der Checklisten Seite bearbeiten.
In der Box wird der aktuelle Checklisten-Fortschritt angezeigt
Darunter befindet sich ein horizontaler Fortschrittsbalken
Die Card ist klickbar und führt zur vollständigen Checkliste-Seite.
Die Startseite ist über die untere Navigationsleiste erreichbar (Tab „Start“).
Wenn der Tab „Start“ aktiv ist, sind Icon + Beschriftung farbig markiert.
Nicht aktive Tabs erscheinen schwarz/nicht-farbig.

Issue: https://github.com/aidavehapi/MoveMate/issues/4

## **US 05 - Profil Einstellungen**
Beschreibung:
Als Nutzer*in
möchte ich in der Profilseite meine Account-Einstellungen und meine Umzugsdaten bearbeiten können,
damit ich meinen Umzug flexibel anpassen kann.

Akzeptanzkriterien:

Die Profilseite ist über das Profil-Icon oben rechts erreichbar

Die Profilseite enthält zwei klar getrennte Bereiche:

2.1 Account

Passwort ändern
Sprache ändern
Abmelden
2.2 Mein Umzug

Zielland
Stadt
Umzugsdatum
Anzahl der Personen
Alter der Personen
Alle Felder in "Mein Umzug" können bearbeitet werden.
Unterhalb der bearbeitbaren Felder befindet sich ein Button mit dem Text „Speichern“.

Wenn Änderungen vorgenommen wurden und der Nutzer auf „Speichern“ klickt, prüft die App, ob die Änderungen Auswirkungen auf die Checkliste haben (z. B. neuer Ort, neues Land, neues Datum).

Falls Auswirkungen vorliegen, erscheint ein Popup mit folgendem Hinweistext:
-„Es gibt neue empfohlene Aufgaben basierend auf Ihren aktualisierten Umzugsdaten. Wie möchten Sie fortfahren?“

Im Popup sieht der/die Nutzer*in drei auswählbare Optionen:

Neue Aufgaben hinzufügen
Alte Checkliste behalten
Checkliste ersetzen
Wenn der/die Nutzer*in „Neue Aufgaben hinzufügen“ wählt:
– Neue Aufgaben werden zur bestehenden Checkliste hinzugefügt
– Aufgaben, die durch die neuen Daten nicht mehr passen, werden markiert mit einem kleinen Hinweis, z. B.: „Nicht mehr relevant für aktuellen Umzug.“

Bei markierten (veralteten) Aufgaben kann der/die Nutzer*in entscheiden:
– Aufgabe behalten
– Aufgabe löschen

Wenn der/die Nutzer*in „Alte Checkliste behalten“ wählt:
– Die Checkliste bleibt unverändert
– Keine neuen Aufgaben werden hinzugefügt
– Keine alten Aufgaben werden markiert

Wenn der/die Nutzer*in „Checkliste ersetzen“ wählt:
– Eine komplett neue Checkliste wird erstellt
– Die alte Checkliste wird vollständig ersetzt

Nach erfolgreichem Speichern erscheint eine kurze Bestätigungsmeldung, z. B.: „Änderungen gespeichert.“

Änderungen werden sofort wirksam und sind beim nächsten Öffnen der Startseite und der Checkliste sichtbar

Issue: https://github.com/aidavehapi/MoveMate/issues/5

## **US 06 - Checkliste Seite**
Beschreibung
Als Nutzer*in
möchte ich eine übersichtliche Umzugscheckliste sehen und bearbeiten können,
damit ich meinen Umzug strukturiert planen, Aufgaben ergänzen, abhaken oder löschen kann.

Akzeptanzkriterien:

Oben wird eine KI-Vorschlagskarte-Karoussel angezeigt, welche Vorschläge für einzelne Aufgaben gibt, die man so übernehmen kann:
Enthält ein KI-Icon, einen Titel („KI-Vorschlag: Aufgabe“) und eine Beschreibung.
Es gibt ein auswählbarer Kreis, um die KI-Aufgabe auszuwählen.
Wird es angeklickt färbt sich der Kreis und die Aufgabe wird als oberste in die Checkliste hinzugefügt
Rechts mittig befindet sich ein runder Pfeil-Button zum Weiterblättern weiterer Vorschläge.
Klickt man auf den Pfeil wird die nächste KI Aufgabe angezeigt und es erscheint ein weiterer Pfeil zum zurückblättern
Wird die Aufgabe gelöscht in der Checkliste, wird der Kreis zum wieder zurückgesetzt
Unter der KI-Box wird der Titel „Umzugscheckliste“ angezeigt.
Daneben ein klickbares Edit-Icon, um den Titel der Checkliste zu bearbeiten.
Unter dem Titel befindet sich ein Eingabefeld mit dem Platzhalter „Schreibe hier eine neue Aufgabe…“.
Rechts daneben ein blauer „+“-Button.
Beim Klick auf „+“ wird die neue Aufgabe direkt unten in die Liste eingefügt.
Die Aufgabenliste zeigt jede Aufgabe in einer eigenen Karte.
Links befindet sich eine Checkbox zum Abhaken.
Rechts befindet sich ein „X“-Button zum Löschen der Aufgabe.
Abgehakte Aufgaben ändern den Zustand des Fortschrittes auf dem Dashboard und die Checklisten Anzeige auf der Startseite.
Die Aufgabe wird weiterhin angezeigt, jedoch als „erledigt“ markiert.
Beim Klick auf das „X“ wird die Aufgabe sofort aus der Liste entfernt.
Die Liste ist scrollbar, wenn viele Aufgaben vorhanden sind.
Der Navigationspunkt „Checkliste“ in der unteren Navigationsleiste ist aktiv.
Icon und Text sind farbig
Alle anderen Tabs sind schwarz/grau.

Issue: https://github.com/aidavehapi/MoveMate/issues/6