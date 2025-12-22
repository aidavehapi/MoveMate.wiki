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

## **US 02 - Login **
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

## **US 03 - Registrierung **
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

