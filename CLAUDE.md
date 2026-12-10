# FOEDIMA-Auswertung

Auswertungshilfe für sechs FÖDiMA-Standortbestimmungen (PIKAS/DZLM), je Messung 1 und 2. Nutzen: Joshua und Kolleginnen.
Schlüssel in `TESTS`: `mult` Multiplikation ZR 100, `add` Addition ZR 100, `sub` Subtraktion ZR 100, `div` Division ZR 100,
`zv100` Zahlverständnis ZR 100, `zr20` Addition und Subtraktion ZR 20. Eine HTML-Datei, läuft nur lokal im Browser.

## Dateien

- `index.html` – die App (Doppelklick oder online). Vanilla JS, keine Abhängigkeiten, kein Build.
- `pdf/standort1-…pdf` bis `standort6-…pdf` – die Original-Arbeitsblätter, nach denen die Aufgabenliste gebaut ist.

## Bedienung / Logik

- Eingabetabelle: Aufgaben untereinander, Kinder nebeneinander (je Kind zwei Spalten: Messung 1 / 2), Fehler/Prozent/Veränderung oben.
  Pro Teilaufgabe ein Feld: leer → ✓ richtig → ✗ falsch → leer.
- Leer = nicht bewertet und zählt nicht mit. Prozent richtig = richtig / (richtig + falsch). Fehler = Anzahl ✗.
- Veränderung = Prozentpunkte (Messung 2 minus Messung 1), nicht relative Prozent.
- Ansichten: Eingabe (Tabelle), Pro Kind (mit Druckblatt), Klasse & Aufgaben (Balken je Aufgabe, Überblick, CSV-Export),
  Klassenübersicht (Druck/PDF): ganze Klasse auf einem Blatt – Überschrift, Klasse, Zeitraum (frei einstellbar, sonst die
  Messdaten), Kennzahlen, je Kind Messung 1/2 + Verlaufsbalken + Veränderung, Sortierung. Export über „Drucken → Als PDF sichern“.
  Diese Angaben liegen in `S.bericht[test]` (neu Dez. 2026; ältere Speicherstände laufen ohne).
- Gruppen: Kinder kommen aus verschiedenen Klassen (z. B. B1–B4). Optionales Feld `kind.gruppe`, wählbar in der Eingabe
  unter jedem Namen („+ neu …“ legt eine an) oder beim Hinzufügen für alle eingefügten Namen. Klassenübersicht filtert nach
  Gruppe oder druckt „jede Gruppe einzeln“ (je Gruppe eine Seite, Kinder ohne Gruppe extra). CSV enthält die Gruppe.
- Wichtig: Schlüssel `foedima-auswertung-v1` und die Struktur von `kinder`/`daten`/`datum` nie ändern – Kolleginnen haben
  dort schon Daten im Browser. Neue Felder nur zusätzlich und optional.
- Aufgaben stehen im Objekt `TESTS` oben im Skript (id, Beschriftung, Lösung). Neue Standortbestimmung = neuer Eintrag dort plus
  Überschrift in `BTITEL`; `ergaenze()` legt fehlende Daten-Fächer in alten Speicherständen an. Vorhandene ids nie ändern.
- Klassenübersicht zeigt nur Kinder, die bei der gewählten Standortbestimmung mindestens eine Bewertung haben.
- Daten: `localStorage` im Browser (Schlüssel `foedima-auswertung-v1`), dazu „Sichern/Laden“ als JSON-Datei.
  Achtung: andere Browser oder anderer Dateipfad = andere Daten → regelmäßig sichern.

## Hosting

GitHub Pages: Repo `edutoolz/foedima` (Remote `git@github-edutoolz:edutoolz/foedima.git`), Adresse https://edutoolz.github.io/foedima/ . Veröffentlichen: `git push`.
Die App sendet nichts, Namen und Ergebnisse bleiben im Browser (localStorage). `pdf/` (Original-Blätter PIKAS/DZLM) ist in `.gitignore`, nie committen.

## Offen

- Die Lösungs-Hinweise bei „passende Aufgabe finden“ sind Beispiele, keine Musterlösung.
- Aufgaben wurden von den PDFs abgetippt; Zahlen einmal gegen das Blatt prüfen.
- Seite ist `noindex` (Meta-Tag in index.html); robots.txt bringt auf github.io/foedima nichts, bleibt nur als Hinweis.
