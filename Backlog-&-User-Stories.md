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
1. Für jede der oben genannten Angaben existiert ein eigenes, klar beschriftetes Inputfeld.  
2. Die Felder verwenden passende Eingabetypen:
   - Datum-Feld  
   - Dropdown  
   - Textfeld  
3. Der Onboarding-Prozess ist als Schritt-für-Schritt-Flow aufgebaut.  
4. Am Ende des Prozesses gibt es einen Button mit der Beschriftung **„Jetzt loslegen“**.  
5. Nach Klick auf den Button:
   - erscheint eine Ladeanimation  
   - wird folgender Text angezeigt:  
     *„Bitte kurz warten. Die App wird gerade personalisiert und eine Checkliste wird für Sie erstellt.“*  
6. Nach Abschluss des Prozesses wird der/die Nutzer*in automatisch zur Startseite (Dashboard) weitergeleitet.  
7. Die App generiert automatisch eine empfohlene Checkliste auf Basis der eingegebenen Daten.  
8. Alle eingegebenen Informationen werden gespeichert.  
9. Nutzer*innen können alle Onboarding-Daten später über die Profil-/Einstellungen-Seite bearbeiten.  

**Issue:** https://github.com/aidavehapi/MoveMate/issues/1

---

## US-02 – Login

**Beschreibung**  
Als Nutzer*in  
möchte ich mich bequem und sicher in die MoveMate-App einloggen können,  
damit ich auf meine gespeicherten Umzugsdaten, meinen Fortschritt und meine persönlichen Einstellungen zugreifen kann.

**Akzeptanzkriterien**
1. Nutzer*in sieht ein Inputfeld **„E-Mail-Adresse“**.  
2. Nutzer*in sieht ein Inputfeld **„Passwort“**.  
3. Nutzer*in kann sich mit gültiger E-Mail-Adresse und Passwort einloggen.  
4. Es gibt einen klickbaren Link **„Passwort vergessen?“**:
   - Nach Klick erscheint ein Hinweis, wie das Passwort zurückgesetzt werden kann.  
5. Es gibt einen klickbaren Button **„Anmelden“**.  
6. Bei falschen Eingaben erscheint eine verständliche Fehlermeldung.  
7. Wenn der Login erfolgreich ist und das Onboarding noch nicht abgeschlossen wurde:
   - startet automatisch der Onboarding-Prozess.  
8. Wenn das Onboarding bereits abgeschlossen wurde:
   - erfolgt die Weiterleitung zum Dashboard.  
9. Nutzer*in kann sich jederzeit aus der App ausloggen.  

**Issue:** https://github.com/aidavehapi/MoveMate/issues/2

---

## US-03 – Registrierung

**Beschreibung**  
Als neue*r Nutzer*in  
möchte ich ein eigenes Konto für die MoveMate-App erstellen können,  
damit meine Umzugsdaten gespeichert werden und ich später erneut darauf zugreifen kann.

**Akzeptanzkriterien**
1. Die Registrierung ist einfach und verständlich aufgebaut.  
2. Nutzer*in sieht ein Inputfeld **„E-Mail-Adresse“**.  
3. Nutzer*in sieht ein Inputfeld **„Passwort erstellen“**.  
4. Nutzer*in sieht einen Button **„Registrieren“**.  
5. Die App prüft, ob die eingegebene E-Mail-Adresse gültig ist.  
6. Die App prüft, ob die E-Mail-Adresse bereits existiert:
   - Falls ja, erscheint die Fehlermeldung *„E-Mail-Adresse bereits vergeben“*.  
7. Das Passwort erfüllt Mindestanforderungen:
   - z. B. mindestens 6 Zeichen.  
8. Bei fehlerhaften Eingaben wird eine passende Fehlermeldung angezeigt.  
9. Nach erfolgreicher Registrierung wird der/die Nutzer*in automatisch zur Login-Seite weitergeleitet.  

**Issue:** https://github.com/aidavehapi/MoveMate/issues/3

---

## US-04 – Startseite (Dashboard)

**Beschreibung**  
Als Nutzer*in  
möchte ich auf einer übersichtlichen Startseite alle wichtigen Informationen zu meinem Umzug sehen,  
damit ich sofort erkenne, was als Nächstes ansteht und wie weit mein Fortschritt ist.

**Akzeptanzkriterien**
1. Es wird ein persönlicher Begrüßungstext angezeigt:
   - z. B. *„Willkommen Aida!“*.  
2. Das Umzugsdatum wird klar sichtbar dargestellt.  
3. Die Umzugsroute wird angezeigt mit:
   - Herkunftsort  
   - Zielort  
   - Pfeil (→) zwischen den Orten  
   - Pin-Icon vor der Ortsangabe  
4. Eine runde Fortschrittsanzeige (Kreisdiagramm) mit Prozentwert ist sichtbar.  
5. Eine separate Card zeigt den nächsten Termin an:
   - Die Card ist klickbar und führt zur Termin-Detailseite.  
6. Eine Checklisten-Card zeigt:
   - den Titel (Default: **„Umzugscheckliste“**)  
   - den aktuellen Fortschritt  
   - einen horizontalen Fortschrittsbalken  
7. Die Checklisten-Card ist klickbar und führt zur vollständigen Checkliste-Seite.  
8. Die Startseite ist über die untere Navigationsleiste (Tab **„Start“**) erreichbar.  
9. Der aktive Tab ist farbig markiert:
   - inaktive Tabs sind grau/schwarz.  

**Issue:** https://github.com/aidavehapi/MoveMate/issues/4

---

## US-05 – Profil & Einstellungen

**Beschreibung**  
Als Nutzer*in  
möchte ich in der Profilseite meine Account-Einstellungen und meine Umzugsdaten bearbeiten können,  
damit ich meinen Umzug flexibel anpassen kann.

**Akzeptanzkriterien**
1. Die Profilseite ist über das Profil-Icon oben rechts erreichbar.  

2. Die Profilseite enthält zwei klar getrennte Bereiche:

   **2.1 Account**
   - Passwort ändern  
   - Sprache ändern  
   - Abmelden  

   **2.2 Mein Umzug**
   - Zielland  
   - Stadt  
   - Umzugsdatum  
   - Anzahl der Personen  
   - Alter der Personen  

3. Alle Felder im Bereich **„Mein Umzug“** sind bearbeitbar.  
4. Es gibt einen Button **„Speichern“**.  
5. Nach Klick auf **„Speichern“** prüft die App, ob sich Änderungen auf die Checkliste auswirken.  
6. Falls Auswirkungen vorliegen, erscheint ein Popup mit folgendem Hinweis:
   - *„Es gibt neue empfohlene Aufgaben basierend auf Ihren aktualisierten Umzugsdaten. Wie möchten Sie fortfahren?“*  

7. Das Popup bietet folgende Auswahloptionen:
   - Neue Aufgaben hinzufügen  
   - Alte Checkliste behalten  
   - Checkliste ersetzen  

8. Nach erfolgreichem Speichern erscheint eine Bestätigungsmeldung:
   - z. B. *„Änderungen gespeichert.“*  
9. Änderungen werden sofort wirksam und sind auf Startseite und Checkliste sichtbar.  

**Issue:** https://github.com/aidavehapi/MoveMate/issues/5

---

## US-06 – Checkliste

**Beschreibung**  
Als Nutzer*in  
möchte ich eine übersichtliche Umzugscheckliste sehen und bearbeiten können,  
damit ich meinen Umzug strukturiert planen und Aufgaben verwalten kann.

**Akzeptanzkriterien**
1. Oben wird ein KI-Vorschlagskarten-Karussell angezeigt.  
2. Jede Vorschlagskarte enthält:
   - KI-Icon  
   - Titel (z. B. *„KI-Vorschlag: Aufgabe“*)  
   - Beschreibung  
3. KI-Aufgaben können ausgewählt und übernommen werden.  
4. Übernommene Aufgaben erscheinen oben in der Checkliste.  
5. Der Titel **„Umzugscheckliste“** ist editierbar.  
6. Neue Aufgaben können hinzugefügt werden über:
   - ein Eingabefeld  
   - einen **„+“-Button**  
7. Jede Aufgabe enthält:
   - eine Checkbox zum Abhaken  
   - einen „X“-Button zum Löschen  
8. Erledigte Aufgaben:
   - beeinflussen den Fortschritt auf Dashboard und Startseite  
   - bleiben sichtbar, werden aber als erledigt markiert  
9. Die Aufgabenliste ist scrollbar, wenn viele Aufgaben vorhanden sind.  
10. Der Navigationspunkt **„Checkliste“** ist aktiv markiert.  

**Issue:** https://github.com/aidavehapi/MoveMate/issues/6
