> **Aufgabe 8 (Rainbow Ball Cube lösen).** Entwickeln Sie eine KI, die es erlaubt, den Rainbow Ball Cube zu lösen.

## Einleitung
Wir haben uns für diese Aufgabe entschieden, da wir sie am spannendsten fanden. Ursprünglich dachten wir es wäre sehr schwer diese Aufgabe zu lösen, aber am Ende war es doch machbar.

## Erklärung der Ideen
Der **Magic Rainbow Ball** ist einem Schiebepuzzle zu vergleichen, weshalb wir uns nochmal die Folien aus der Vorlesung zu diesem Thema angeschaut haben. Daher wussten wir, dass wir lediglich eine A* Suche auf einen **Game Tree** durchführen müssen. Zuerst musste man jedoch eine Klasse schreiben, welche den Zustand eines **Magic Rainbow Balls** abbildet und Methoden wie vor allem **possibleMoves()**, **move()** und **manhattenDistance()** unterstützt. Als dies geschafft war, fiel es uns einfach den A* Algorithmus, wie er im Skript beschrieben ist mit einer **Priority queue** zu implementieren.

## Evaluierung
Es gab nirgends wirklich bemerkenswerte Schwierigkeiten. Wenn man gut programmieren kann und die im oberen Punkt beschriebenen Aspekte versteht, ist es sehr leicht die Aufgabe zu lösen.

## Fazit
Unsere Implementierung findet in wenigen Sekunden einen Lösungsweg der immer ungefähr 20 Schritte benötigt, um den **Magic Rainbow Ball** zu lösen, wenn dieser gut durchgemischt ist. Falls er nicht durchgemischt ist, werden natürlich kürzere Wege gefunden.