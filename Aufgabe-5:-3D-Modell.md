> **Aufgabe 5 (3D-Modell).** Erweitern Sie die vorherige Aufgabe so, das aus mehreren Bildern eines Rainbow Balls/Zauberwürfels ein 3D-Modell berechnet und abgespeichert wird. Stellen Sie das 3D-Modell passend dar. *Hinweis:* Sie brauchen Bilder, wo mehrere Seiten eines Objektes gleichzeitig zu sehen sind, damit wir diese auf eine geeignete Art und Weise rendern können.

## Einleitung

Bei der Aufgabenstellung ein 3D-Modell zu erstellen waren wir uns direkt einig, dass wir in diesem Projektteil ein möglichst schönes Ergebnis erzielen wollen. Um dies umzusetzen haben wir uns verschiedene Möglichkeiten angeschaut und ausprobiert. Zuerst müssen wir uns aber überlegen, wie wir aus den über die Handykamera aufgenommen Bilder des Videostreams Informationen über den Zustand des Rubik's Cubes, sowie des Magic Rainbow Balls gewinnen.

## Erklärung der Ideen

### Ermitteln der Zustände

#### Rubik's Cube
Unsere Strategie, um den Gesamtzustand des Cubes herauszufinden, war folgende. Jede Seite wird einzeln gescannt. Wir müssen also die Objekterkennung so gestalten, dass sie Würfelseiten erkennt. Dann kann der Nutzer den Cube möglichst so vor die Kamera halten, dass eine einzelne Seite erkennbar ist. Dadurch erhalten wir einen Bildausschnitt der vorgezeigten Seite. Jetzt können wir die Farben der Würfelteile erhalten, indem wir vorerst die RGB an folgenden Koordinaten des Bildausschnittes auslesen:
```
x, y, w (width), h (height) beschreiben ein Rechteck, in dem eine Würfelseite erkannt wurde

( x + 1/6 * w | y + 1/6 * h ) → oben links

( x + 3/6 * w | y + 1/6 * h ) → oben mitte

( x + 5/6 * w | y + 1/6 * h ) → oben rechts

( x + 1/6 * w | y + 3/6 * h ) → mitte links

( x + 3/6 * w | y + 3/6 * h ) → mitte mitte

( x + 5/6 * w | y + 3/6 * h ) → mitte rechts

( x + 1/6 * w | y + 5/6 * h ) → unten links

( x + 3/6 * w | y + 5/6 * h ) → unten mitte

( x + 5/6 * w | y + 5/6 * h ) → unten rechts
```

Jeder ermittelte RGB-Wert wird in den **Lab-Farbraum** umgerechnet. Anschließend wird mit dem gewonnenen Werten die wahrgenommene Farbdistanz (**Delta E**) zu 6 Lab-Farbwertern berechnet, welche die 6 Farben eines Rubik's Cubes repräsentieren. Wir nehmen nun an das ein gemessener RGB z.B. rot ist, wenn **Delta E** zu dem repräsentativen Lab-Farbwert von rot am kleinsten ist. Dieser Vorgang wird für alle neun Teile der Seite durchgeführt. Dies wiederum kann man für alle 6 Seiten des Würfels wiederholen.

#### Magic Rainbow Ball
Am Anfang hatten wir die Idee einfach die Struktur „Ball mit Ring“ mittels Object Detection zu erkennen und dann über Farbanteile in dem gewonnenen Bildausschnitt mittels K-Means (Farbclustering) herauszufinden, welche Farbe der Ball und welche Farbe der Ring hat. Wir haben auch überlegt die Balles zu bestimmen, weil man diese Information auch für Validierungszwecken hätte nutzen können. Diese Idee haben wir aber erstmal zurückgestellt und ein Objekterkennungsmodell erstellt, welches alle Ringe und Bälle des Magic Rainbow Balls einzeln erkennt und dann nur noch nach Überlappungen bei gefundenen Bildausschnitten sucht. So konnten wir Aussagen treffen wie z.B. die rote Kugel liegt im blauen Ring. Da dies sehr gut funktioniert hat, haben wir die vorherige Idee nicht mehr nachverfolgt.

### Visualisierung

#### Erste Ansätze mit pygame

Bei der 3D-Modellierung wurden wir vor eine Herausforderung gestellt. Wie können wir die aus der Objekterkennung geparsten Daten als 3D-Modell realisieren. Zunächst kam uns das Python-Package ```pygame```, welches wir schon einmal in einer Übung eingesetzt haben, in den Sinn. Mit diesem kann man ein Koordinatensystem erstellen und Punkte darin zu Linien und Flächen verbinden. Diesen Ansatz verfolgten wir auch zunächst, bis wir mit den vorgefertigten geometrischen Körpern (Würfel und Dodekaeder) Probleme bekamen diese zu den eigentlich gewollten Rubik's Cube und Magic Rainbow Ball zu modellieren. Durch die eher „steife“ Implementierung der Koordinatenpunkte und deren Verbindungen war es fast unmöglich die Kugeln für den Magic Rainbow Ball zu erstellen, geschweige denn die Einfärbung ordentlich zu programmieren. Nach mehreren gescheiterten Versuchen sind wir zu dem Entschluss gekommen die ```pygame``` Variante zu verwerfen und uns lieber auf die umfangreichere Blender-Software zu konzentrieren, auf welche wir bei Recherchen gestoßen sind.

#### Die Blender Software

In Blender konnten wir für die Modellierung der geometrischen Körper die gleichen mathematischen Formeln und Koordinaten wie bei der ```pygame``` Variante nutzen, was uns einige anfängliche Arbeit ersparte. Ebenfalls vereinfachte die Blender Software durch schon vorgefertigte Formen wie Kugeln und Ringe die weitere Arbeit an den Modellen. Des Weiteren war es von Vorteil, dass Blender die sogenannte Blender-Python-API besitzt. Mit Hilfe dieser war es uns dann möglich die einzelnen Objekte mit einem Python-Script zu verändern, verschieben und zu färben.

## Evaluierung

Die anfängliche Nutzung von ```pygame``` hat einige Zeit gekostet und war somit ein kleinerer Rückschlag. Dennoch konnten die mathematischen Koordinaten für den Dodekaeder übernommen werden.<br>
Die Nutzung von Blender gestaltete sich zunächst als schwierig, da wir noch nie mit dieser Software gearbeitet haben und zugehörige Dokumentation nicht sehr einsteigerfreundlich ist. Dennoch denken wir, dass dies der richtige Schritt war, um das bestmögliche Ergebnis der 3D-Modellierung zu erzielen, denn sobald man sich in Blender eingearbeitet hat lässt sich sehr effizient mit der Software arbeiten.

## Fazit

Abschließend waren wir sehr zufrieden mit den Ergebnissen unserer Arbeit. Die anfänglichen Schwierigkeiten das 3D-Modell mit Hilfe vom Rython-Package ```pygame``` zu realisieren als auch die ersten Hürden Blender zu nutzen konnten relativ schnell überwunden werden und haben uns nicht zu sehr aufgehalten. Die mathematischen Voraussetzungen für die Modellierung der geometrischen Körper waren auch eher niedrig, weswegen wir mit ausschließlich guten Gefühlen diese Aufgabe abschließen konnten.