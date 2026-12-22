# tc-koordinaten-export
- Auslesen: Die Workspace API liefert Einzelpunkte und Distanzmessungen über getSinglePointMarkups() und getMeasurementMarkups()
- Einheiten: Der Viewer liefert Millimeter 2, die App exportiert Meter mit drei Nachkommastellen.
- CSV-Aufbau: PunktNr; E (X); N (Y); H (Z); Art, mit wählbarem Trennzeichen, Präfix und Startnummer.
