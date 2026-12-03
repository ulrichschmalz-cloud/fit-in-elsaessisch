[README.md](https://github.com/user-attachments/files/35823476/README.md)
# Fit in... Elsässisch – interaktive Übungsstation

Begleit-App zum Selbstlernlehrgang „Fit in... Elsässisch“ (40 Lektionen, Übungs-, Zwischen- und Abschlussklausur).
Autor: Ulrich Schmalz

## Veröffentlichen (GitHub Pages)
1. Repository `fit-in-elsaessisch` im Konto `ulrichschmalz-cloud` anlegen.
2. `index.html`, `README.md` und den Ordner `audio/` hochladen.
3. Settings → Pages → Branch `main`, Ordner `/ (root)` → Save.
4. Die App läuft dann unter https://ulrichschmalz-cloud.github.io/fit-in-elsaessisch/ – genau dorthin führen die QR-Codes im PDF
   (`#l01` … `#l40` für die Lektionen, `#uebung`, `#zwischen`, `#abschluss` für die Klausuren).

## Stationen je Lektion
Karteikarten · Quiz · Lückentext · Satzbau · Sprechstation (Aufnahme, Wiedergabe, Download, Checkliste zur Selbstkorrektur) · Hörstation & Kultur.
Punkte („Storichs-Punkte“) und Abzeichen werden nur lokal im Browser gespeichert.

## Sprecheraufnahmen hinterlegen (authentische Stimmen)
Für Elsässisch gibt es keine synthetische Stimme. Die App verweist darum auf authentische Original-Beiträge (INA, Rund Um).
Zusätzlich gibt es für jeden Satz einen Platz für Aufnahmen elsässischer Sprecherinnen und Sprecher:

| Datei | Inhalt |
|---|---|
| `audio/l01_s1.mp3` … `l01_s3.mp3` | Sprechaufgaben 1–3 der Lektion 1 |
| `audio/l01_s11.mp3` … `l01_s17.mp3` | Dialogzeilen 1–7 der Lektion 1 |
| `audio/l01_dialog.mp3` | ganzer Dialog der Lektion 1 |
| `audio/uebung_s1.mp3` usw. | Vorbilder für die Sprechteile der Klausuren |

Danach den Dateinamen in `audio/manifest.json` eintragen, z. B. `["l01_s1.mp3","l01_dialog.mp3"]`.
Erst dann zeigt die App „▶ Vorbild“ mit Tempowahl (0,75 / 0,9 / normal; Standard: A1 0,75 · A2 0,9 · B1 normal).
Ist kein Eintrag vorhanden, führt der Knopf „🎧 Original-Stimmen“ zum authentischen Beitrag der Lektion.
