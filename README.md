# tc-koordinaten-export
- Auslesen: Die Workspace API liefert Einzelpunkte und Distanzmessungen über getSinglePointMarkups() und getMeasurementMarkups()
- Einheiten: Der Viewer liefert Millimeter 2, die App exportiert Meter mit drei Nachkommastellen.
- CSV-Aufbau: PunktNr; E (X); N (Y); H (Z); Art, mit wählbarem Trennzeichen, Präfix und Startnummer.

Vorbereitung:

Pages aktivieren: Gehe zu Settings → Pages, wähle Deploy from a branch, dann den Branch main und den Ordner / (root) und klicke auf Save.
Testen: Die Veröffentlichung kann bis zu 10 Minuten dauern. Öffne dann diese Adresse, es muss der JSON-Text erscheinen:
https://saturdayevening.github.io/tc-koordinaten-export/manifest.json

- URL's in manifest.json anpassen
- Öffne in Trimble Connect die Projekteinstellungen → Apps & Capabilities → Add Custom und gib die Adresse der manifest.json ein.
