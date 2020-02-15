# Vorwort

Falls sie die App noch nicht installiert haben drücken sie bitte [hier](https://github.com/RFeuerhack/GKI_Abschlussprojekt/wiki/App-installieren), um sich das Tutorial zur Installation anzusehen. In der von uns entwickelten App gibt es drei verschiedene Anwendungsbereiche, diese lassen sich über ein Menü, welches sich in der oberen linken Ecke befindet, wählen.

# Cube & Ball Detection

Der erste Anwendungsbereich, der sich in der App nutzen lässt, zeigt an, wo auf dem von der Kamera des Smartphones erfassten Bild sich ein **Rubik's Cube** oder ein **Magic Rainbow Ball** befindet, dieser wird dann mit einem schwarzen Rechteck umrandet.<br><br>
<img src="https://github.com/RFeuerhack/GKI_Abschlussprojekt/blob/master/wiki/images/cubeball.jpg" width="200"/>
# Cube State Detection

Als nächstes gibt es die Möglichkeit den Zustand eines Rubik's Cubes zu erfassen, dazu hält man den Rubik's Cube gerade vor die Kamera und drückt, sobald die Vorschau der Seite mit dem Original übereinstimmt, auf das Feld mit der entsprechenden Farbe, des mittleren Feldes des Würfels, am unteren Rand des Bildschirms. Dabei ist zu beachten, dass der Würfel die richtige Oberseite hat. Es sollen die vier Seiten Blau, Orange, Grün und Rot mit der weißen Seite nach oben erfasst werden, bei der gelben Seite soll sich Blau oben befinden und bei der weißen Seite Grün. Wenn man alle Seiten erkannt hat, kann man auf den Pfeil in der rechten unteren Ecke drücken und sich das Modell im JSON-Format in die Zwischenablage kopieren, diese lässt sich dann mit Blender darstellen.
<br>
<br>
[Hier geht's zum Blender Tutorial](https://github.com/RFeuerhack/GKI_Abschlussprojekt/wiki/Blender-benutzen)<br><br>
<img src="https://github.com/RFeuerhack/GKI_Abschlussprojekt/blob/master/wiki/images/cubedetect.jpg" width="200"/>
<img src="https://github.com/RFeuerhack/GKI_Abschlussprojekt/blob/master/wiki/images/cubedetect2.jpg" width="200"/>

# Ball State Detection

Bei der letzten Anwendung der App geht es um die Erfassung des Zustands eines Magic Rainbow Balls. Hier sucht der Nutzer sich einen Ring aus, welchen er erkennen möchte, diesen drückt er in der Ringauswahl. Sobald der gewünschte Ring entsperrt ist, kann der Nutzer den jeweiligen Ring vor die Kamera halten und den entsperrten Ring wieder sperren, sobald die Ballfarbe erkannt wurde. Falls Probleme entstehen, kann man den Ring gedrückt halten, um die aktuell erkannte Farbe zu überprüfen oder manuell die Farbe zu wählen. Dieses Verfahren wird für alle Ringe des Magic Rainbow Balls wiederholt. Des Weiteren gibt es die drei Funktionen:
* Prüfen, ob der gescannte Zustand des Magic Rainbow Balls konsistent ist
* Lösen, zeigt einen Lösungsweg für den Magic Rainbow Balls, hierbei wird immer die Farbe der Kugel benannt und darauffolgend von welchem Ring zu welchem Ring diese verschoben werden soll<br>
**!geht nur wenn der aktuelle Zustand konsistent ist!**
* Exportieren, den Zustand als JSON-String in die Zwischenablage kopieren, um ihn mit unserem [Blender Skripten als 3D-Modell darzustellen](https://github.com/RFeuerhack/GKI_Abschlussprojekt/wiki/Blender-benutzen)<br>
**!geht nur wenn der aktuelle Zustand konsistent ist!**
<br>

**Achtung:** Manchmal denkt man, dass man alle Farben richtig erkannt hat, aber es ist sehr einfach z.B. hellblau und cyan oder rot und pink zu verwechseln, selbst bei geeigneten Lichtverhältnissen. Falls das Modell nicht konsistent ist, nachdem alle Ringe erkannt und gesperrt wurden, empfehlen wir alle Ringe mit einem langen Druck durchzugehen, und zu überprüfen ob die aktuelle Farbe richtig gesetzt ist. Wenn das Modell konsistent ist wird das Lösen sicher funktionieren.
<br>
<br>
<img src="https://github.com/RFeuerhack/GKI_Abschlussprojekt/blob/master/wiki/images/balldetected.jpg" width="200"/>
<img src="https://github.com/RFeuerhack/GKI_Abschlussprojekt/blob/master/wiki/images/solution.jpg" title="Lösungsweg für den Magic Rainbow Ball" width="200"/>