# QuizPWA

Offline-fähige Quiz-PWA, die Fragen aus Text, PDF (pdf.js) oder Fotos (Tesseract.js OCR) generiert. Keine Server- oder API-Abhängigkeiten.

## Funktionen
- Upload von Fotos (OCR mit Tesseract.js) und PDFs (pdf.js) sowie manuelle Texteingabe
- Automatische Spracherkennung (Englisch, Deutsch, Französisch, Spanisch, Italienisch)
- Offline-Fragenerzeugung (Heuristiken, keine API)
- Review/Bestätigung/Ändern/Löschen der generierten Fragen
- Multiple-Choice-Quiz mit Fortschrittsbalken
- Lokale Highscores (localStorage: Punkte, Datum, Sprache)
- PWA: manifest.json + Service Worker (cache-first, offline nach erstem Laden)
- Modernes, mobiles Design (Indigo/Purple)

## Lokale Entwicklung
1. Dateien z. B. mit einem einfachen HTTP-Server ausliefern:
   - Python 3: `python3 -m http.server`
2. Seite im Browser öffnen: `http://localhost:8000/project/`
3. Nach dem ersten Laden kann die App offline genutzt werden.

## Deployment auf GitHub Pages
1. Dieses Repository erstellen oder die Dateien in einen neuen Branch `gh-pages` pushen.
2. In den Repository-Einstellungen unter "Pages" die Quelle auf `gh-pages` setzen (Root).
3. Warten, bis Pages gebaut ist. Die App ist dann unter `https://USERNAME.github.io/REPO/` erreichbar.

Hinweise:
- pdf.js und Tesseract.js werden per CDN geladen. Beim ersten Besuch ist also Internetzugriff nötig; danach funktioniert die App im Flugmodus dank Service Worker Cache.
- Für Tesseract kann die automatische Spracherkennung variieren; die Quizsprache richtet sich nach der Texteingabe/Extraktion.
- Highscores und gespeicherte Fragen liegen nur im lokalen Browser-Speicher.
