---

**Hinweis zum Backlog-Stand**  
Das vorliegende Product Backlog enthält alle zum aktuellen Zeitpunkt geplanten und priorisierten User Stories für das MVP von MoveMate.  
Der Umfang entspricht dem definierten Projektstand und kann im weiteren Projektverlauf im Sinne eines agilen Vorgehens angepasst oder erweitert werden.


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

**## US 07 - App UI Aufbau**
**Beschreibung**
Als Nutzer*in 
möchte ich, dass meine Umzugsassistenz app strukturiert und einfach zu bedienen ist,
damit ich sehr schnell zurecht finde.

**Akzeptanzkriterien**
1. Das Design ist schlicht, hell und nicht überladen.
2. Das App-Logo ist im oberen Bereich der App immer sichtbar („Sticky Header“), unabhängig davon, auf welcher Seite man sich befindet.
3. Rechts oben befindet sich ein Profil-Icon (Männchen).
  – Das Icon ist klickbar und führt direkt zu den Profil-Einstellungen.
4. Am unteren Bildschirmrand gibt es eine Navigationsleiste. Sie enthält folgende Menüpunkte:
    - Startseite
    - Checkliste
    - Termine
    - Dokumente
5. Das aktuell ausgewählte Menü ist farbig hervorgehoben (Icon + Beschriftung farbig).
    - Nicht aktive Menüpunkte sind schwarz bzw. ausgegraut.

Notiz:
Jede der oben genannten App-Seiten (Startseite, Checkliste, Termine, Dokumente, Profil) wird in einer separaten User Story detailliert beschrieben.

Issue: https://github.com/aidavehapi/MoveMate/issues/7


**## US 08 - Termine Seite**
**Beschreibung:**  
Als Nutzer*in möchte ich auf der Termine-Seite alle meine Umzugstermine übersichtlich als Karten sehen,  
damit ich auf einen Blick erkenne, welche Termine als Nächstes anstehen.

**Akzeptanzkriterien:**

1. Die Termine-Seite ist über den Navigationspunkt „Termine“ in der unteren Leiste erreichbar.

2. Alle Termine werden als einzelne Karten dargestellt.

3. Jede Termin-Karte enthält:
   - einen Titel
   - ein Datum
   - eine Uhrzeit
   - Ein Ort

4. Die Termine werden automatisch nach Datum sortiert:
   - der nächste anstehende Termin wird immer ganz oben angezeigt
   - weitere Termine folgen chronologisch

5. Neue Termine erscheinen sofort in der Liste und werden korrekt einsortiert.

6. Gelöschte Termine werden sofort aus der Liste entfernt.

7. Wenn keine Termine vorhanden sind, wird ein Hinweistext angezeigt
   (z. B. „Noch keine Termine vorhanden“).

8. Die Termine-Seite ist scrollbar, wenn viele Termine existieren.

9. Der Navigationspunkt „Termine“ ist aktiv hervorgehoben:
   - Icon und Text sind farbig
   - andere Tabs sind grau/schwarz

Issue: https://github.com/aidavehapi/MoveMate/issues/8


## **US 09 - Dokumente Seite**
**Beschreibung**  
Als Nutzer*in  
möchte ich wichtige Dokumente zu meinem Umzug hochladen, ansehen und verwalten können,  
damit ich alle relevanten Unterlagen zentral an einem Ort gespeichert habe.

**Akzeptanzkriterien**
1. Auf der Dokumenten-Seite gibt es einen Button **„Hochladen“**.  
2. Beim Klick auf **„Hochladen“** öffnet sich der native Dateiauswahldialog des Geräts.  
3. Hochgeladene Dokumente werden untereinander in Kartenform angezeigt.  
4. Wenn viele Dokumente vorhanden sind, ist die Liste scrollbar.  
5. Jede Dokumenten-Card enthält:
   - einen Herunterladeb-Icon zum Herunterladen des Dokuments
   - ein Papierkorb-Icon zum Löschen des Dokuments  
6. Beim Klick auf das Papierkorb-Icon wird das Dokument gelöscht.  
7. Beim Klick auf das Herunterladen-Icon wird das Dokument lokal heruntergeladen.  
8. Beim Klick auf eine Dokumenten-Card wird das Dokument in einem neuen Tab geöffnet.  
9. Hochgeladene Dokumente bleiben gespeichert und sind bei erneutem Öffnen der Seite verfügbar. 

Issue: https://github.com/aidavehapi/MoveMate/issues/9

## **US 10 - KI-basierte Checklisten-Generierung**
**Beschreibung:**  
Als Nutzer*in
möchte ich nach Abschluss des Onboardings oder nach späteren Änderungen meiner Umzugsdaten automatisch eine empfohlene Umzugscheckliste erhalten,  
damit meine Aufgaben stets zu meiner aktuellen Umzugssituation passen.

**Akzeptanzkriterien:**
1. Nach Abschluss des Onboardings wird im Hintergrund automatisch eine Checkliste generiert.
2. Die generierte Checkliste basiert auf den eingegebenen Daten:
   - Zielland
   - Zielstadt
   - Umzugsdatum
   - Anzahl der umziehenden Personen
   - Alter der Personen
3. Die generierte Checkliste enthält empfohlene Aufgaben, die für den jeweiligen Umzug relevant sind
   (z. B. bei Umzug in die Schweiz: „Wohnsitz anmelden (Schweiz)“).
3.1 Wenn die Umzugsdaten später im Profilbereich ("Mein Umzug") geändert werden,  
    kann die Checkliste neu generiert werden, abhängig von der Nutzerentscheidung im Popup, welches in der Story US Profil Einstellungen definiert ist
4. Die automatisch erzeugten Aufgaben erscheinen vollständig in der Checkliste-Seite:
   - mit Checkbox  
   - löschbar  
   - editierbar  
   - gleichberechtigt mit eigenen Aufgaben
5. Nutzer*innen können generierte Aufgaben wie eigene Aufgaben bearbeiten:
   - abhaken  
   - löschen  
   - neue Aufgaben hinzufügen

Issue: https://github.com/aidavehapi/MoveMate/issues/10


## **US 11 - Mehrsprachigkeit**
**Beschreibung:**  
Als Nutzer*in 
möchte ich in den Profil-Einstellungen die Sprache der App ändern können,  
damit ich die MoveMate-App in einer für mich verständlichen Sprache nutzen kann.

**Akzeptanzkriterien:**
1. Die Sprachoption befindet sich im Bereich "Account" in den Profileinstellungen.
2. Nutzer*in sieht ein Dropdown oder Auswahlmenü mit verfügbaren Sprachen (z. B. Deutsch, Englisch).
3. Beim Auswählen einer Sprache passt sich die App-Sprache unmittelbar an.
4. Textlabels, Buttons, Beschriftungen und Fehlermeldungen erscheinen automatisch in der gewählten Sprache.
7. Die gewählte Sprache bleibt gespeichert, auch wenn die App neu geöffnet wird.

Issue: https://github.com/aidavehapi/MoveMate/issues/11

## **US 12 - Automatische KI-Analyse des Umzugsdatums (Empfohlene Reihenfolge)**
**Beschreibung:**  
Als Nutzer*in möchte ich, dass die App mein Umzugsdatum analysiert und mir eine empfohlene Reihenfolge für meine Umzugsaufgaben vorschlägt,  
damit ich weiß, welche Aufgaben ich zuerst erledigen sollte und nichts Wichtiges zu spät angehe.

**Akzeptanzkriterien:**

1. Die App analysiert das im Onboarding oder Profil hinterlegte Umzugsdatum.
2. Auf Basis des Umzugsdatums erstellt die KI eine empfohlene Reihenfolge für relevante Aufgaben
   (z. B. früh erledigen vs. kurz vor dem Umzug).
3. Die empfohlene Reihenfolge wird als Hinweis oder Orientierung dargestellt
   (z. B. durch Sortierung, Hervorhebung oder Text-Hinweise).
4. Die Reihenfolge stellt **nur eine Empfehlung** dar und verändert keine Aufgaben automatisch.
5.  Wenn sich das Umzugsdatum ändert, passt die KI ihre Empfehlungen entsprechend an.
6.  Die empfohlene Reihenfolge unterstützt die bestehende Checkliste
   und ersetzt keine manuell erstellten Aufgaben.

Issue: https://github.com/aidavehapi/MoveMate/issues/12

## **US 13 - Notizen-Funktion innerhalb von Aufgaben**
**Beschreibung:**  
Als Nutzer*in
möchte ich zu einzelnen Aufgaben in meiner Umzugscheckliste eine kurze Notiz hinzufügen oder bearbeiten können,  
damit ich zusätzliche Informationen wie Hinweise oder Details direkt bei der Aufgabe speichern kann.

**Akzeptanzkriterien:**
1. Nutzer*in kann bei einer bestehenden Aufgabe ein Notizfeld öffnen und Text eingeben
2. Notizen bestehen aus einfachem Freitext
3. Eine Aufgabe zeigt nur dann ein Notiz-Icon an, wenn tatsächlich Text in der Notiz vorhanden ist.
4. Wird die Notiz geleert, verschwindet das Notiz-Icon automatisch.
5. Notizen werden gespeichert, sobald der Nutzer das Notizfeld verlässt (genauer UI-Flow wird später definiert).
6. Notizen beeinflussen den Aufgabenstatus nicht:
7. Jede Aufgabe kann genau **eine** Notiz enthalten.
9. Alle gespeicherten Notizen bleiben persistent und sind beim erneuten Öffnen der App sichtbar.

Issue: https://github.com/aidavehapi/MoveMate/issues/13

## **US 14 - KI-Vorschlag für einzelne Aufgaben in Checkliste Seite**
**Beschreibung:**  
Als Nutzer*in 
möchte ich KI-basierte Vorschläge für relevante Umzugsaufgaben erhalten,  
damit ich wichtige Aufgaben schneller erkenne und diese direkt in meine persönliche Checkliste übernehmen kann.

**Akzeptanzkriterien:**
1. Die KI-Vorschläge basieren auf den gespeicherten Umzugsdaten (z. B. Zielland, Stadt, Datum, Anzahl der Personen).
2. Die KI generiert mehrere mögliche Aufgabenempfehlungen, die im UI als Karussell angezeigt werden
   (UI-Verhalten ist in der Checklisten-Story definiert).
3. Nutzer*innen können vorgeschlagene Aufgaben auswählen und in ihre persönliche Checkliste übernehmen.
4. Übernommene Aufgaben erscheinen als neue Aufgaben in der Checkliste und werden dynamisch in die Fortschrittsanzeige einbezogen.
5. Wenn eine übernommene KI-Aufgabe später gelöscht wird über X, wird der Vorschlag entsprechend zurückgesetzt
   (UI-Verhalten ist in der Checklisten-Story beschrieben).
6. KI-Vorschläge werden unabhängig von der initialen Checklisten-Generierung erzeugt und können jederzeit angezeigt oder durchblättert werden.
7. Die KI-Vorschläge sind vollständig optional und verändern die Checkliste nur nach aktiver Auswahl durch den/die Nutzer*in.

Issue: https://github.com/aidavehapi/MoveMate/issues/14

## **US 15 - Fortschrittsanzeige in %**
**Beschreibung**:
Als Nutzer*in 
möchte ich auf der Startseite eine visuelle Fortschrittsanzeige sehen,  die sich dynamisch anpasst, wenn Aufgaben hinzugefügt, gelöscht oder als erledigt markiert werden,  
damit ich jederzeit schnell erkennen kann, wie weit ich mit meinem Umzug bin.

**Akzeptanzkriterien:**
1. Auf der Startseite wird ein kreisförmiges Fortschrittsdiagramm angezeigt (farbiger Ring mit Prozentzahl).
2. Der Fortschrittswert wird dynamisch berechnet nach folgender Formel:  
   (Anzahl erledigter Aufgaben ÷ Gesamtanzahl der Aufgaben) × 100
3. Der Prozentwert wird sichtbar im Inneren des Fortschrittskreises angezeigt.
4. Der blaue Fortschrittsring passt sich automatisch an den berechneten Prozentwert an.
5. Änderungen an Aufgaben beeinflussen den Fortschritt dynamisch:
   - Wenn eine Aufgabe erledigt oder wieder „un-erledigt“ markiert wird,
   - wenn eine neue Aufgabe hinzugefügt wird,
   - oder wenn eine Aufgabe gelöscht wird:

   → Der Fortschritt wird neu berechnet  
   → Der farbige Ring aktualisiert sich entsprechend  
   → Der Prozentwert passt sich automatisch an
6. Der Fortschrittswert kann niemals über **100 %** oder unter **0 %** liegen.
7. Wenn keine Aufgaben existieren, zeigt die Fortschrittsanzeige „0 %“ an.
8. Anzeige ist nicht klickbar, dient nur zur viusellen Veraunschaulichung

Issue: https://github.com/aidavehapi/MoveMate/issues/15