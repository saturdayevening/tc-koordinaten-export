# tc-koordinaten-export
Was macht die Erweiterung:

- Auslesen: Die Workspace API liefert Einzelpunkte und Distanzmessungen über getSinglePointMarkups() und getMeasurementMarkups()
- Einheiten: Der Viewer liefert Millimeter, die App exportiert Meter mit drei Nachkommastellen.
- CSV-Aufbau: PunktNr; E (X); N (Y); H (Z); Art, mit wählbarem Trennzeichen, Präfix und Startnummer.

Vorbereitung:

Auf GitHub:
- URL's in manifest.json anpassen
- Pages aktivieren: Gehe zu Settings → Pages, wähle Deploy from a branch, dann den Branch main und den Ordner / (root) und klicke auf Save.


Auf Trimble Connect:
- Öffne in Trimble Connect die Projekteinstellungen → Apps & Capabilities → Add Custom und gib die Adresse der manifest.json ein: https://saturdayevening.github.io/tc-koordinaten-export/manifest.json
