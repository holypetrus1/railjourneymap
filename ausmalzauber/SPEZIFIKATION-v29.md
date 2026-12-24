# Lottes Malzauber

[App öffnen](https://holypetrus1.github.io/railjourneymap/ausmalzauber/v29.html)

## Nutzung

Die App öffnet sich direkt im Browser über einen Link. Hauptgerät ist ein iPhone mit Safari. Maus und Trackpad am Mac sollen ebenfalls funktionieren. Es gibt keine Anmeldung, keine Installation und keinen Server für die Zeichnungen.

## Motive

Die Galerie zeigt pro Kategorie sechs handverlesene Motive aus dem ursprünglichen Bildbogen. Die Vorlagen bleiben proportional und enthalten keine Bedienelemente aus Screenshots.

| Tiere | Prinzessinnen | Weltraum |
| --- | --- | --- |
| Kätzchen | Prinzessin | Astronautin |
| Häschen | Meerjungfrau | Rakete |
| Rehkitz | Fee | Alien |
| Einhorn | Blumeneinhorn | Mondpause |
| Fuchs | Prinzessin mit Kätzchen | Planeten |
| Schildkröte | Schloss | Roboter |

## Malen

- Ein Tipp auf das Bild öffnet eine große Malfläche. Kategorien erscheinen nur in der Galerie. Im Hochformat liegen die Werkzeuge unter dem Bild, im Querformat auf kleinen Geräten daneben.
- Ein Fingertipp setzt einen Punkt. Ein gezogener Strich bleibt in der Startfläche, selbst wenn der Finger über den Rand rutscht. Beim Abheben kann eine neue Fläche gewählt werden.
- Stift, Glitzer, Washi und Radierer haben eine einstellbare Größe. Der Fülleimer färbt die angetippte Fläche vollständig. Eine erneute Füllung ersetzt dort auch frühere Striche.
- Das Glitzerspray besteht aus einer dünnen, körnigen Grundfarbe und locker verteilten Punkten in Pink, Lila und Gelb.
- Washi verwendet die gewählte Farbe mit weißen und violetten Verzierungen. Bei violettem Grund ersetzt Gelb den zweiten Ton. Zur Wahl stehen Sterne, Herzen, Punkte, Streifen und Karos.
- Rückgängig und Wiederholen gelten pro Motiv. Leeren verlangt eine Bestätigung und kann rückgängig gemacht werden.
- Die App sichert den Bearbeitungsverlauf lokal im Browser. Das funktioniert, solange der Speicher verfügbar ist und erhalten bleibt. Bei einem Speicherfehler warnt die App. Für dauerhafte Kopien dient der PNG-Export mit weißem Hintergrund, Farbe und Konturen.

## Technische Umsetzung

Die eigenständige HTML-Datei enthält CSS, JavaScript und 18 eingebettete PNGs. Eine Malebene und eine transparente Konturebene teilen sich das Bildraster mit 708 × 960 Pixeln. Die Ausgangsmotive messen jeweils 236 × 320 Pixel. Eine vergrößerte Darstellung erzeugt keine zusätzlichen Bilddetails.

Pointer Events erfassen Finger und Maus. Die App rechnet die Eingabeposition relativ zum angezeigten Rechteck in Bildkoordinaten um. Das Drehen des Geräts ändert nur die Darstellung. Die Malfläche unterdrückt Scrollgesten. Eine zweite Berührung soll keinen weiteren Strich beginnen.

Die App bestimmt die Flächen beim Öffnen des Motivs. Sie erweitert die Linien in einer Hilfsmaske, nummeriert zusammenhängende Innenflächen und ordnet die Randpixel wieder zu. Die sichtbaren Konturen behalten ihre Stärke. Größere Lücken können weiterhin Bereiche verbinden, sehr feine Details können getrennt werden.

## Prüfschritte für Änderungen

1. Alle drei Kategorien öffnen, sechs Motive je Kategorie zählen und jedes Bild öffnen und füllen.
2. Beim Kätzchen auf der Stirn ansetzen und bis in den Körper ziehen. Kopf auf Farbe, Körper auf unveränderten Hintergrund und Konturen auf Schwarz prüfen.
3. Das Bild drehen, erneut malen, danach Rückgängig und Wiederholen prüfen. Den Tab neu laden und dasselbe Bild wieder öffnen.
4. Glitzer und alle fünf Washi-Muster testen. Die Wiedergabe nach Rückgängig und Wiederholen muss pixelgleich bleiben.
5. Leeren abbrechen, anschließend bestätigen und rückgängig machen. PNG öffnen und Farbe sowie Linien prüfen.
6. Den veröffentlichten Link auf einem echten iPhone in Safari öffnen. Finger am Rand loslassen, eine zweite Berührung ausprobieren und ein Bild in Fotos sichern.
