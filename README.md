# weather_app

Kleine Kommandzeilen-App in Python, die das aktuelle Wetter einer frei wählbaren Stadt abfragt. 
Die Daten kommen von der kostenlosen Open-Meteo API, ein API-Key ist nicht nötig

Funktionen
- Stadt per Eingabe wählen
- Umwandlung des Städtenamens in Koordinaten über die Open-Meteo Geocoding API
- Abfrage der aktuellen Temperatur über die Open-Meteo Forecast API
- Mehere Abfragen hintereinander, Beenden mit Eingabe von "Q"
- Hinweise bei unbekannten Städten, statt dass das Programm abstürzt

Technologien
- Python 3
- requests für HTTP-Anfragen
- Open-Meteo API
