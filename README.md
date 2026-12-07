# Магазин · Lesewerkstatt

Gruppen-App für Kapitelmans „Russische Spezialitäten“ (Timothy, Nikolai, Luca).
Gebaut mit fertigen Bibliotheken: Shoelace (UI), epub.js (Buch-Reader), PDF.js, docx-preview und pptx-preview (Dateien ansehen) und Firebase (Anmeldung, Daten).

## Wie es funktioniert
- **Anmelden:** Name wählen, eigenes Passwort. Beim ersten Mal legst du das Passwort fest. Keine E-Mail nötig.
- **Buch:** liegt nur verschlüsselt im Repo (`book.enc`). Den Schlüssel bekommen nur die drei Angemeldeten.
  Bei 100 % hat jede Seite die gleiche Grösse, alle sehen also gleich viel Text pro Seite. Auf dem Handy passt sich die Seite an.
- **Markieren:** Text markieren → Aufgabe wählen → Speichern, oder „KI“ schreiben lassen.
- **Arbeitsbereich** (Menü ☰): freie Seite wie Notion (Tiptap, mitgeliefert in vendor/: „/“ für Überschrift, Liste, Checkliste, Tabelle – Zellen und mehrere Tabellen markierbar, Zellen verbinden; „@“ Person; „+“ Notiz verlinken), Aufgaben, Produkt, wer online ist, Dateien.
- **Gruppenchat:** schwebendes Fenster unten rechts, überall.
- **Dateien** liegen geschützt in Firebase (nicht im öffentlichen Repo), in Stücken. Max. 10 MB pro Datei.

## Firestore-Regeln
```
rules_version = '2';
service cloud.firestore { match /databases/{db}/documents {
  function ok() { return request.auth != null && request.auth.token.email in ['timothy@magazin-lesewerkstatt.app','nikolai@magazin-lesewerkstatt.app','luca@magazin-lesewerkstatt.app']; }
  match /{c}/{id} { allow read, write: if ok() && c in ['notes','progress','buch','dateien','teile','chat','online','seiten']; }
} }
```

## Ändern / Updaten
Claude im Projekt sagen, was anders sein soll. Claude ändert `index.html` und lädt es hoch. Nach ca. 1 Minute ist die neue Version für alle da. Notizen bleiben erhalten.
