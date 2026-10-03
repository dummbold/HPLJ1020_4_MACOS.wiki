# Software

Ich werde die Installation der Software hier nicht bis ins kleinste Detail beschreiben. Wenn ihr da nicht fit seid lasst euch von der KI beraten. Jedoch werde ich auf ein paar Grundlagen und Stolperfallen eingehen die ihr wissen müsst, damit ihr nicht in zeitraubende Sackgassen lauft.

## Installation des Betriebssystems

Der Raspberry Pi nutzt ein eigenes Linux. Ihr müsst zunächst den Raspberry Pi Imager auf eurem (Host-)Rechner installieren (von der Raspberry Homepage), die SD Karte am Rechner einstecken und dann den Pi und das System wählen und auf die Karte spielen. Bei meinem Pi 2 war es dieses:

<img width="684" height="484" alt="Bildschirmfoto 2026-10-03 um 17 38 15" src="https://github.com/user-attachments/assets/890caca7-871b-4634-b46f-c094666220df" />

Das System ist bei jedem Modell anders, nur achtet darauf – wie schon geschrieben – dass ihr keinen Desktop installiert. Der ist unnötig.

Ich bin KEIN Shell-Script-Freak sondern Mac-User. Obwohl ich es mal studiert habe ist mir die Shell ein Graus und im Jahr 2026 eigentlich völlig obsolet. Aber die ganze Installation die wir vornehmen läuft nur über die Shell und im Betrieb bringt uns der Desktop gar nichts! Sie kostet nur Speicherplatz auf der Karte. Also lasst sie weg.

Wichtig: aktiviert SSH (nur mit Passwort), damit ihr über den Mac auf den Rechner zugreifen könnt.

Die Übertragung dauert ein paar Minuten - habt Geduld!

Dann legt ihr die Karte in den Slot des Raspi und haucht ihm Leben ein.

Der Router wird dann eine IP vergeben und ihr könnt euch im Terminal mit:

`ssh username@{IP}`

auf eurem Pi anmelden. Der Eingabepromt ändert sich auf grün und zeigt jetzt nicht mehr den Namen eures Rechners, sondern den eures Pi. Ihr seid drin. Alles weitere passiert hier.

## Installation von CUPS

Lasst euch von der KI erklären was ihr tun müsst!

Normalerweise hängt der Raspi im Netz

WICHTIG: Ihr könnt während der Installation die hplib installieren oder foo2zfs. Ersteres ist die offizielle Bibliothek von Hewlett-Packard, die Bibliothek mit dem Namen der sich liest als sei die Katze über die Tastatur gehuscht ist ein GitHub-Projekt. 

_Ihr MÜSST ZWINGEND auf dem Raspberry foo2zfs installieren!_ 

Der Raspi hat einen ARM-Prozessor und hplib ist nicht für ARM kompiliert. Das es kein freies Projekt ist wäre das eine Aufgabe von HP - haben sie aber nicht gemacht. Falls euch die KI nicht fragt was ihr installieren wollt macht sie darauf aufmerksam. (Diese Erkenntnis hat mich mehrere Stunden wertvolle Lebenszeit gekostet!)

Denkt auch daran einen automatischen Start von CUPS einzurichten, damit 


## Installation des Display-Treibers

### Grundlegendes

### Installation Python

### Installation der Treiber