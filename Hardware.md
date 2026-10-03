## Hardware

Wenn ihr einen Pi ausschließlich als Druckerserver nutzt ist die Prozessorbelastung eigentlich nie so hoch, dass eine aktive Kühlung nötig ist. Ich hatte ein offenes Pi-Gehäuse rumliegen und habe den dazugehörigen Ventilator angeschlossen - weil ich ihn eben hatte und oben im Deckel kein Loch lassen wollte. Allerdings ist er nicht geschaltet und läuft durch. Aber er ist sehr genügsam und verbraucht nur minimal Strom. Wenn ihr einen Pi ab Generation 3 nehmt könnt ihr einen gesteuerten Ventilator einbauen - aber das ist eigentlich nicht nötig solange der Drucker nicht acht Stunden ununterbrochen läuft.

Das Display wird an +/GND und die beiden I2C-Steckplätze des Pi angeschlossen. Das ist alles auf der Platine bezeichnet. Wenn ihr das System installiert habt müsst ihr in der Raspi-Config den I2C-Bus noch einschalten. Das war es dann aber auch schon.


<img width="320" height="248" alt="Klein (IMG_6822)" src="https://github.com/user-attachments/assets/a9c8fe71-f601-42de-9b93-355f0670ae14" />
<img width="320" height="191" alt="Klein (IMG_6823)" src="https://github.com/user-attachments/assets/a0d1d8b2-9e54-4895-b74f-dcb55b5a2a45" />

Ein bisschen Hirnschmalz hat mich die Befestigung des Displays gekostet, bis mir die geniale Maker-Idee kam: ich habe auf die Rückseite des Displays mit dickem Nano-Tape ein Stückchen stabilen Kunstoff geklebt dass 4mm unten vorsteht. Das habe ich so zugeschnitten, dass es genau in die Buchse für das Flachkabel passt, an die man einen Monitor an den Pi anschließen kann. Ich benutze diesen Flachbandstecker also nur passiv als Halterung! Nano-Tape ist hier das ideale Werkzeug, da es sehr weich ist und die Höhenunterschiede durch die elektronischen Bauelemente überwindet. Und es hält ewig.

## Speicherkarte

Für unsere Zwecke reicht es aus, den Raspberry Pi über eine SD-Speicherkarte zu betreiben. Wenn ihr keinen Desktop installiert reichen 16GB in der Regel aus. Nur wenn ihr den Desktop installiert, mehrere Druckjobs gleichzeitig laufen habt oder gar eine ganze Gruppe auf den Drucker zugreift könnt ihr auch 32GB nehmen. Achtet bei der Auswahl darauf eine Speicherkarte zu nehmen, die für beständiges Lesen und Schreiben ausgelegt ist. Das ist sehr wichtig, denn jeder Druckjob schreibt Daten auf die Karte und löscht sie wieder. Die Standard-Foto-SD-Karten verlieren sehr schnell an Qualität und damit Speicherkapazität. Die sind nicht für ständiges Lesen und Schreiben ausgelegt!

Ich kaufe für mein Raspis immer Original Raspberry-Karten. Die sind auch nicht viel teurer als Qualtitätskarten und da kann ich sicher sein, dass sie alle notwendigen Vorgaben erfüllen.


<img width="301" height="226" alt="RPI-MSD-32_Raspberry-Pi-microSDHC-Speicherkarte-A2-Class-10-U3-32GB_299609_" src="https://github.com/user-attachments/assets/95da4e58-c26c-4bb0-88de-d43d1a25637b" />

(Bildnachweis: Raspberry)

