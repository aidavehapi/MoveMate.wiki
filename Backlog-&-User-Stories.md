Das folgende Product Backlog zeigt exemplarisch ausgewählte User Stories für das MVP von MoveMate.  
Die User Stories leiten sich aus den identifizierten Nutzerbedürfnissen ab und decken die zentralen Kernfunktionen der digitalen Umzugsassistenz ab.  
Zu jeder User Story sind Akzeptanzkriterien definiert.

---

## US-01 – Onboarding

**Beschreibung**  
Als Nutzer*in möchte ich einen klar geführten Onboarding-Prozess durchlaufen,  
damit MoveMate meinen individuellen Umzug versteht und automatisch eine passende Checkliste erzeugen kann.

**Daten, die erfasst werden sollen**
- Zielland  
- Zielstadt  
- Umzugsdatum  
- Anzahl der Personen  
- Alter je Person  

**Akzeptanzkriterien**
- Für jede der oben genannten Angaben existiert ein eigenes, klar beschriftetes Inputfeld  
- Die Felder verwenden passende Eingabetypen (z. B. Datum-Feld, Dropdown, Textfeld)  
- Der Onboarding-Prozess ist als Schritt-für-Schritt-Flow aufgebaut  
- Am Ende des Prozesses gibt es einen Button mit der Beschriftung **„Jetzt loslegen“**  
- Nach Klick erscheint eine Ladeanimation mit folgendem Text:  
  *„Bitte kurz warten. Die App wird gerade personalisiert und eine Checkliste wird für Sie erstellt.“*  
- Nach Abschluss des Prozesses wird der/die Nutzer*in automatisch zur Startseite (Dashboard) weitergeleitet  
- Die App generiert automatisch eine empfohlene Checkliste auf Basis der eingegebenen Daten  
- Alle eingegebenen Informationen werden gespeichert  
- Nutzer*innen können alle Onboarding-Daten später über die Profil-/Einstellungen-Seite bearbeiten  

**Issue:** https://github.com/aidavehapi/MoveMate/issues/1

---

## US-02 – Login

**Beschreibung**  
Als Nutzer*in  
möchte ich mich bequem und sicher in die MoveMate-App einloggen können,  
damit ich auf meine gespeicherten Umzugsdaten, meinen Fortschritt und meine persönlichen Einstellungen zugreifen kann.

**Akzeptanzkriterien**
- Nutzer*in sieht ein Inputfeld **„E-Mail-Adresse“**  
- Nutzer*in sieht ein Inputfeld **„Passwort“**  
- Nutzer*in kann sich mit gültiger E-Mail-Adresse und Passwort einloggen  
- Es gibt einen klickbaren Link **„Passwort vergessen?“**  
  - Nach Klick erscheint ein Hinweis, wie das Passwort zurückgesetzt werden kann  
- Es gibt einen klickbaren Button **„Anmelden“**  
- Bei falschen Eingaben erscheint eine verständliche Fehlermeldung  
- Wenn der Login erfolgreich ist und das Onboarding noch nicht abgeschlossen wurde:  
  - Start des Onboarding-Prozesses  
- Wenn das Onboarding bereits abgeschlossen wurde:  
  - Weiterleitung zum Dashboard  
- Nutzer*in kann sich jederzeit aus der App ausloggen  

**Issue:** https://github.com/aidavehapi/MoveMate/issues/2

---

## US-03 – Registrierung

**Beschreibung**  
Als neue*r Nutzer*in  
möchte ich ein eigenes Konto für die MoveMate-App erstellen können,  
damit meine Umzugsdaten gespeichert werden und ich später erneut darauf zugreifen kann.

**Akzeptanzkriterien**
- Die Registrierung ist einfach und verständlich  
- Nutzer*in sieht ein Inputfeld **„E-Mail-Adresse“**  
- Nutzer*in sieht ein Inputfeld **„Passwort erstellen“**  
- Nutzer*in sieht einen Button **„Registrieren“**  
- Die App prüft, ob die eingegebene E-Mail-Adresse gültig ist  
- Die App prüft, ob die E-Mail-Adresse bereits existiert  
  - Falls ja, erscheint die Fehlermeldung *„E-Mail-Adresse bereits vergeben“*  
- Das Passwort erfüllt Mindestanforderungen (z. B. mindestens 6 Zeichen)  
- Bei Fehlern wird eine passende Fehlermeldung angezeigt  
- Nach erfolgreicher Registrierung wird der/die Nutzer*in automatisch zur Login-Seite weitergeleitet  

**Issue:** https://github.com/aidavehapi/MoveMate/issues/3

---

## US-04 – Startseite (Dashboard)

**Beschreibung**  
Als Nutzer*in  
möchte ich auf einer übersichtlichen Startseite alle wichtigen Informationen zu meinem Umzug sehen,  
damit ich sofort erkenne, was als Nächstes ansteht und wie weit mein Fortschritt ist.

**Akzeptanzkriterien**
- Es wird ein persönlicher Begrüßungstext angezeigt (z. B. *„Willkommen Aida!“*)  
- Das Umzugsdatum wird klar sichtbar dargestellt  
- Die Umzugsroute wird angezeigt mit:
  - Herkunftsort  
  - Zielort  
  - Pfeil (→) zwischen den Orten  
  - Pin-Icon vor der Ortsangabe  
- Eine runde Fortschrittsanzeige (Kreisdiagramm) mit Prozentwert ist sichtbar  
- Eine separate Card zeigt den nächsten Termin an  
  - Die Card ist klickbar und führt zur Termin-Detailseite  
- Eine Checklisten-Card zeigt:
  - den Titel (Default: **„Umzugscheckliste“**)  
  - den aktuellen Fortschritt  
  - einen horizontalen Fortschrittsbalken  
- Die Checklisten-Card ist klickbar und führt zur vollständigen Checkliste-Seite  
- Die Startseite ist über die untere Navigationsleiste (Tab **„Start“**) erreichbar  
- Der aktive Tab ist farbig markiert, inaktive Tabs sind grau/schwarz  

**Issue:** https://github.com/aidavehapi/MoveMate/issues/4

---

## US-05 – Profil & Einstellungen

**Beschreibung**  
Als Nutzer*in  
möchte ich in der Profilseite meine Account-Einstellungen und meine Umzugsdaten bearbeiten können,  
damit ich meinen Umzug flexibel anpassen kann.

**Akzeptanzkriterien**
- Die Profilseite ist über das Profil-Icon oben rechts erreichbar  

**Bereich: Account**
- Passwort ändern  
- Sprache ändern  
- Abmelden  

**Bereich: Mein Umzug**
- Zielland  
- Stadt  
- Umzugsdatum  
- Anzahl der Personen  
- Alter der Personen  

- Alle Felder im Bereich **„Mein Umzug“** sind bearbeitbar  
- Es gibt einen Button **„Speichern“**  
- Nach dem Speichern prüft die App, ob sich Änderungen auf die Checkliste auswirken  
- Falls ja, erscheint ein Popup mit folgendem Hinweis:  
  *„Es gibt neue empfohlene Aufgaben basierend auf Ihren aktualisierten Umzugsdaten. Wie möchten Sie fortfahren?“*

**Auswahloptionen**
- Neue Aufgaben hinzufügen  
- Alte Checkliste behalten  
- Checkliste ersetzen  

- Nach erfolgreichem Speichern erscheint eine Bestätigungsmeldung  
- Änderungen sind sofort wirksam und sichtbar  

**Issue:** https://github.com/aidavehapi/MoveMate/issues/5

---

## US-06 – Checkliste

**Beschreibung**  
Als Nutzer*in  
möchte ich eine übersichtliche Umzugscheckliste sehen und bearbeiten können,  
damit ich meinen Umzug strukturiert planen und Aufgaben verwalten kann.

**Akzeptanzkriterien**
- Oben wird ein KI-Vorschlagskarten-Karussell angezeigt  
- Jede Karte enthält:
  - KI-Icon  
  - Titel (z. B. *„KI-Vorschlag: Aufgabe“*)  
  - Beschreibung  
- Aufgaben können ausgewählt und übernommen werden  
- Übernommene Aufgaben erscheinen oben in der Checkliste  
- Der Titel **„Umzugscheckliste“** ist editierbar  
- Neue Aufgaben können über ein Eingabefeld und einen **„+“-Button** hinzugefügt werden  
- Jede Aufgabe enthält:
  - Checkbox zum Abhaken  
  - „X“-Button zum Löschen  
- Erledigte Aufgaben beeinflussen den Fortschritt auf Dashboard und Startseite  
- Aufgaben bleiben sichtbar, werden aber als erledigt markiert  
- Die Aufgabenliste ist scrollbar  
- Der Navigationspunkt **„Checkliste“** ist aktiv markiert  

**Issue:** https://github.com/aidavehapi/MoveMate/issues/6
