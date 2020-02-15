> **Aufgabe 1 (Objekt-Erkennung).** Untersuchen Sie verschiedenste Möglichkeiten mithilfe von neuronalen Netzen, Objekte auf einem Bild zu erkennen. Eine ausführliche Anleitung hierzu finden Sie zum Beispiel unter [medium.com/coinmonks/tensorflow-object-detection-with-custom-objects-34a2710c6de5](https://medium.com/coinmonks/tensorflow-object-detection-with-custom-objects-34a2710c6de5).

## Vorgehensweise
Wir haben nicht wirklich lange nach einer Alternative zu TensorFlow für diese Aufgabe gesucht, da es uns empfohlen wurde. Dies aber auch zu Recht, da in der Zeit, in der wir nach Alternativen gesucht haben, nicht wirklich eine vergleichbares Framework gefunden haben, welches so mächtig und gut dokumentiert ist wie TensorFlow. Wir sind nicht dem in der Aufgabenstellung vermerkten Link gefolgt, sondern haben selber nach einer kurzen Google-Suche folgende Seite gefunden:
<br>
<br>
[https://www.tensorflow.org/lite/models/object_detection/overview](https://www.tensorflow.org/lite/models/object_detection/overview)
<br>
<br>
Auf der Seite wird von Google sehr schön auf eine simple Art und Weise erklärt, was Object Detection ist. Außerdem wird das TFLite Framework vorgestellt, welches es ermöglicht TensorFlow-Modelle auch auf leistungsschwächeren Geräten, wie z.B. Smartphones und Raspberry Pis auszuführen. Auf dieser Seite kam uns erstmals die Idee eine App zu machen, um die folgenden Aufgaben zu lösen. Es hat für uns einfach Sinn gemacht ein Handy zu benutzen, da jedes Handy eine eingebaute Kamera hat und  die Idee einen Videostream zu haben, in dem **Detections** markiert werden, mochten wir alle. Nach einer kurzen Recherche haben wir auf YouTube ein [Video](https://www.youtube.com/watch?v=3ORkKG_tVSg) gefunden, welches gezeigt hat, dass TFLite unsere Anforderungen erfüllen kann. Auf der Seite auf der Google TFLite vorstellt, haben sie auch ein Repository mit einem Beispielprojekt verlinkt, was uns sehr gelegen für [Aufgabe 2](https://github.com/RFeuerhack/GKI_Abschlussprojekt/wiki/Aufgabe-2:-L%C3%B6sung-nachvollziehen) kam.


