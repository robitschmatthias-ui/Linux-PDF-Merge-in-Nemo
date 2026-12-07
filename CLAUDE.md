# CLAUDE.md – PDF Merge in Nemo

## Verbindliche Entscheidungen – nicht erneut nachfragen

Getroffen vom Repo-Inhaber am 12.10.2026:

- **Windows-Version liegt in einem eigenen Repo**, nicht in diesem. Dieses Repo bleibt Linux/Nemo-only.
- **„Als PDF konvertieren" überschreibt nie**: Existiert die Ziel-PDF, wird automatisch `Name (2).pdf`, `Name (3).pdf` … verwendet und in der Abschlussmeldung genannt.
- **Advanced Merge, A4-Anpassung bei Bildern**: Bilder, die auf A4 mindestens 200 DPI erreichen, füllen die Seite; kleinere bleiben in Originalgröße zentriert (`bild_auf_a4`). So beschreibt es auch der Tooltip.
- **Advanced Merge, A4 + Hoch-/Querformat**: falsch ausgerichtete Seiten werden erst um 90° gedreht, dann auf A4 eingepasst (nicht nur verkleinert).
- **07.12.2026: Bilder ohne A4-Anpassung (Quick, Advanced „Original") behalten ihre Größe, werden aber auf höchstens A4 verkleinert** (`bild_in_bildgroesse`), im Format des Bildes. Grund: Fotos ohne DPI-Angabe gelten als 72 DPI und wurden Seiten von etwa 1,4 m. Gleich in der Windows-Version.
- **07.12.2026: Bei MPO-Dateien (Handy-JPEG mit HDR-Gain-Map oder Tiefenkarte) nur das Hauptbild** (`bild_img2pdf`, `--first-frame-only`). img2pdf fügt sonst jedes Bild, das nicht als Vorschaubild markiert ist, als eigene Seite ein – die Gain-Map erschien als dunkle graue Doppelseite. Mehrseitige TIFFs und GIF-Frames bleiben mehrere Seiten. Bilder immer über `bild_info` + `bild_img2pdf` umwandeln, nie `img2pdf` direkt. Gleich in der Windows-Version.

## Verhältnis zum PDF-OCR-Converter

Der [PDF-OCR-Converter](https://github.com/robitschmatthias-ui/PDF-OCR-Converter) („Merge & OCR to DOCX") fügt PDFs **selbst** per pypdf zusammen (`src/merge_and_ocr.py`) und ruft dieses Repo nicht auf – geprüft am 12.10.2026.

## Technik

- Skripte müssen mit **LF**-Zeilenenden eingecheckt werden (bash bricht sonst auf Linux).
- pdftk-Drehung immer **relativ** (`right`), nie absolut (`east`) – sonst bleiben Seiten mit bestehender `/Rotate` ungedreht.
- LibreOffice immer über `lo_konvertieren` aufrufen (eigenes Profil per `-env:UserInstallation`), sonst schlägt die Konvertierung fehl, wenn LibreOffice offen ist.
- Texte in zenity-Dialogen sind Pango-Markup: dynamische Inhalte (Dateinamen, Fehlertexte) durch `esc` schicken.
- Advanced Merge schreibt nie direkt nach `$OUTPUT`: alle Varianten erzeugen `$FINAL`, das erst bei Erfolg neben das Ziel kopiert und atomar umbenannt wird.
