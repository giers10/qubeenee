# qubeenee
## Lochkartengenerator für Quantencomputer  
https://giers.io/qubeenee

### Konzept

Interface für quantencomputer mit dem sich simulierte Bits und Qubits im vergleich ansteuern lassen.  
Einen Bit (1, 0) steuert man durch einen Knopf an, z.B. eine Taste auf der Tastatur (gedrückt, nicht gedrückt).  
Einen Qubit hingegen kann man steuern wie einen 3D-Vektor in einer Kugel, so kann man sich die Energieflächenwahrscheinlichkeitsräume auf dem bohr'schen Atom vorstellen. Um ein Qubit anzusteuern bietet sich daher statt einer Taste eine Kugel an, in der eine weitere Kugel zu bewegen ist. Das ganze kann gut in einem virtuellen 3D-Raum passieren, da es hier keine Kollision geben muss, wenn die hand in die äussere Kugel greift um die innere Kugel zu bewegen. VR? Leap-Motion?

### Steuerung mit qubeenee

Linker Hand ein Bit: Anklicken um State auf [1] oder [0] zu setzen  
Rechter Hand ein Qubit: Kugel bewegen um State einen Möglichen State zwischen [0][0][0] und [1][1][1] zu setzen  
Die beiden kleinen "Knöpfe" starten / stoppen die Aufnahme der (Qu)Bit-States auf die Lochkarte im Hintergrund.  

### Nachdenken über Schnitstellen für Qubits

Es ist geschickt sich einen Qubit als 3-dimensionalen Vektor vorzustellen.  
Statt on- oder off-state, wie beim Bit, ist es beim QuBit zusätzlich die Position der Energie im atomaren Raum, die gespeichert wird.  
Dessen Zentrum ist gut per x y z darzustellen.  
X Y Z lassen sich räumlich, wie auch als Farbe (3 Farbkanäle: RGB) darstellen.  

Ein Bit (1, 0) steuert man durch einen Knopf an, durch eine Taste auf der Tastatur z.B. (gedrückt, nicht gedrückt).  
Wie steuert man am geschicktesten einen 3D Vektor an?  
Es bietet sich statt einer Taste eine Kugel an, in der eine weitere Kugel zu bewegen ist.  
Ich habe sehr gute Erfahrungen mit dem 3D-Sculpting in VR gemacht dank stereoskopischer Sicht und 3D-Erfassung meiner Handposition.  
Mit Tools wie LEAP Motion kann man 3D-Vektoren ebenfalls gut ansteuern.  
Jedenfalls passiert dies in einem visualisiertem virtuellen 3D-Raum, auch da es hier keine Kollision gibt ist dies geschickt.   
