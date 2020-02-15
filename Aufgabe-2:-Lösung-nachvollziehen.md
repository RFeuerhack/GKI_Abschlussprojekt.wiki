> **Aufgabe 2 (Lösung nachvollziehen).** Suchen und installieren Sie eine
fertige Objekterkennungslösung, z.B. zur Erkennung von Werkzeugen. Testen
Sie, wie gut und wie schnell diese fertige Lösung funktioniert. *Hinweis:* Zu
bevorzugen sind Lösungen, die keine Cloud-Api benutzen.

## Vorgehensweise

Wie in [Aufgabe 1](https://github.com/RFeuerhack/GKI_Abschlussprojekt/wiki/Aufgabe-1:-Objekt-Erkennung) bereits erwähnt, gibt es auf der Webseite, auf der wir uns zu Object Detection und TFLite informiert haben, einen Link zu einem Repository mit einem TFLite Beispielprojekt für Android, welches wir im Rahmen dieser Aufgabe versucht haben zum Laufen zu bringen. Dies hat sich als sehr einfach herausgestellt. Wir mussten lediglich das Repository klonen und das verlinkte Verzeichnis in Android Studio als Projekt ausführen. Dann nur noch die App bauen und ausführen und schon hatten wir eine App auf unseren Handys mit der wir diverse Gegenstände (90 Stück z.B. Autos, Menschen, TV, Flasche, ...) erkennen konnten. Hier kam uns der Gedanke, dass wir theoretisch sobald wir selber Modelle haben diese nur im Beispielprojekt austauschen müssten, damit die vorgebaute App **Rubic's Cube** und **Magic Rainbow Balls** erkennen kann. Dies haben wir später auch zum vorläufigen Testen der Modelle, bevor wir eine eigene App hatten, gemacht. Die App erkennt die Dinge, die Sie erkennen soll, sehr gut und sehr schnell in dem Video der Handykamera, jedoch gibt es auch eine Menge sogenannter **False Positive Detections**. Das heißt, dass Dinge als etwas erkannt werden was sie eigentlich nicht sind.

![](https://www.tensorflow.org/lite/models/object_detection/images/false_positive.png)

