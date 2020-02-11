> **Aufgabe 5 (3D-Modell).** Erweitern Sie die vorherige Aufgabe so, das ausmehreren Bildern eines Rainbow Ball Cubes/Zauberw ̈urfel ein 3D-Modellberechnet und abgespeichert wird. Stellen Sie das 3D-Modell passend dar. *Hinweis:* Sie brauchen Bilder, wo mehrere Seiten eines Objektes gleichzeitigzu sehen sind.

## Einleitung

Bei der Aufgabenstellung ein 3D-Modell zu erstellen waren wir uns direkt einig dass wir in diesem Projektteil ein möglichst schönes Ergebnis erzielen wollen. Um dies umzusetzen haben wir uns verschiedene Möglichkeiten angeschaut und ausprobiert. Die als JSON-Objekt geparsten Werte der Objekterkennung konnten einfach als python dictionary angelegt werden, weswegen wir eine python Anwendung zur Erstellung des Modells benötigten. 

## Erklärung der Ideen

### Erste Ansätze mit pygame

Bei der 3D-Modellierung wurden wir vor eine Herausforderung gestellt. Wie können wir die aus der Objekterkennung geparsten Daten als 3D-Modell realisieren. Zunächst kam uns das pygame package in den Sinn, mit dem man ein Koordinatensystem erstellen und Punkte darin zu Linien und Flächen verbinden kann. Diesen Ansatz verfolgten wir auch zunächst, bis wir mit den vorgefertigten geometrischen Körpern (Würfel und Dodekaeder) Probleme bekamen diese zu den eigentlich gewollten Zauberwürfel und Rainbow Ball zu modellieren. Durch die eher „steife“ Implementierung der Koordinatenpunkte und deren Verbindungen war es fast unmöglich die Kugeln für den Rainbow Ball zu erstellen, geschweige denn die Einfärbung ordentlich zu programmieren. Nach mehreren gescheiterten Versuchen sind wir zu dem Entschluss gekommen die pygame Variante zu verwerfen und uns lieber auf die umfangreichere Blender-Software zu konzentrieren, auf welche wir bei Recherchen gestoßen sind.

### Die Blender Software

In Blender konnten wir für die Modellierung der geometrischen Körper die gleichen mathematischen Formeln und Koordinaten wie bei der pygame Variante nutzen, was uns einige anfängliche Arbeit ersparte. Ebenfalls vereinfachte die Blender Software durch schon vorgefertigte Formen wie Kugeln und Torus-Objekte die weitere Arbeit an den Modellen. 

## Evaluierung

## Fazit

