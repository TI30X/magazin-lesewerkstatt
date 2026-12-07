# Магазин · Lesewerkstatt

Notiz-App für Kapitelmans „Russische Spezialitäten“ (Timothy, Nikolai, Luca). Gebaut mit Shoelace (UI), mark.js (Markieren/Suche) und Firebase (Anmeldung, Daten).
Das Buch liegt NICHT im Repo. Es wird einmal hochgeladen und liegt geschützt in Firebase. Lesen kann es nur, wer den Gruppen-Code kennt.

## Einmal einrichten (Timo, ca. 10 Min)
1. **Firebase:** console.firebase.google.com → Projekt erstellen → „Firestore Database“ → erstellen (Europa).
   Unter „Regeln“ diesen Text einfügen und veröffentlichen:
   ```
   rules_version = '2';
   service cloud.firestore { match /databases/{db}/documents {
     match /notes/{id} { allow read, write: if true; }
     match /progress/{id} { allow read, write: if true; }
   } }
   ```
   Dann Zahnrad → Projekteinstellungen → „Web-App hinzufügen“ (`</>`) → den Block `firebaseConfig = {...}` kopieren und Claude schicken.
2. **GitHub:** Claude legt das Repo an und schaltet GitHub Pages ein. Den Link schickst du Nikolai und Luca.
3. Nach dem Anmelden einmal das Buch (.txt) hochladen.

## Benutzen (alle)
1. Link öffnen, oben „Ich bin“ wählen, Gruppen-Code eingeben (nur beim ersten Mal).
2. Text im Buch markieren → Aufgabe wählen → „Markieren“ (sofort gespeichert) oder „Mit Notiz“.
3. Seitenzahl aus dem gedruckten Buch nachtragen.
4. „Fortschritt“: eigene Aufgaben abhaken.
5. ChatGPT/Claude-Knöpfe öffnen den Chat daneben, mit Zitat und Leitfrage schon drin.

## Ändern / Updaten
Einfach Claude im Projekt sagen, was anders sein soll. Claude ändert die Datei und lädt sie hoch. Nach ca. 1 Minute ist die neue Version für alle da, die Notizen bleiben erhalten.

Hinweis: Wer den Link kennt, kann die Notizen sehen und ändern. Nur in der Gruppe teilen.
