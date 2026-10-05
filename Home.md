# Welcome to the HPLJ1020_4_MACOS Wiki!

>🇺🇸🇬🇧🇫🇷🇪🇸🇮🇹🇪🇺🇺🇦🇦🇺🇫🇮🇨🇿🇧🇷🇨🇦🇰🇿🇨🇴🇲🇶🇳🇬🇸🇨🇪🇭🇺🇾🇺🇬🏳️🏴‍☠️
>
>_International users:_
>
>_This Text is intentionally written in german language. Please use your Browsers translation feature. A translation from german into other languages mainly generates better results then a translation from any language (especially english) into german due to the linguistic specifications of the languages. German is one of the most complex languages that can easily be auto-translated into less complex languages. Thanks for your compliance an let me know your experience._
>
---

## Wer druckt heute noch auf so einem alten Ding?

Ich! Und viele andere Menschen auch. Als mein Bruder mir vor ca. 10 Jahren den damals ausgemusterten Drucker schenkte wies er mich darauf hin, dass es Schwierigkeiten gibt ihn am Mac zu betreiben. Mehr wusste er auch nicht. Ich habe dann mal ein bisschen recherchiert und die Besonderheiten herausgefunden: der LJ 1020 wurde 2005 als reiner "Host-based" Drucker eingeführt. Er ist robust und langlebig, aber dumm wie Brot! Sprich: er kann die Druckdaten vom Rechner nicht selbst aufbereiten. Diese Aufbereitung übernimmt der Host-Rechner. Der schickt dann fertig aufbereitete Daten und der LJ 1020 druckt sie nur noch aus. Allerdings war dieses Modell nie für den Mac-Markt bestimmt. Auf verschlungenen Wegen fand ich schließlich eine gepatchte Treiberversion für den LJ 1022 in der Version 1.6.1, mit der ich den Drucker viele Jahre lang am Mac betrieben habe. Und ich drucke zeitweise sehr viel.

<img width="500" height="500" alt="hp-laserjet-1020" src="https://github.com/user-attachments/assets/579f3b94-044a-4472-ba13-ab709c6ac79e" />

(Bildnachweis: Hewlett-Packard)


Der große Vorteil des Druckers: Die Kartuschen sind unschlagbar billig. Man bekommt sie heute tw. für 10-15€ - die komplette Kartusche mit Druckwerk! Der Drucker ist zwar nicht der schnellste, aber wirklich langlebig und unkompliziert.

## Warum der HP LaserJet 1020 heute einen Druckerserver braucht

Der HP LaserJet 1020 stammt aus dem Jahr 2005 und wird über USB direkt an einen Computer angeschlossen. Mit MacOS 27 (Golden Gate) wird die alte Treibertechnik jedoch nicht mehr unterstützt – der Drucker wird zwar noch erkannt, kann aber nicht mehr drucken. Statt den zuverlässigen Drucker deshalb ausmustern zu müssen, übernimmt nun ein kleiner Raspberry Pi mit CUPS die Verbindung: Der Mac druckt über das Netzwerk zum Raspberry Pi und dieser kümmert sich um die Kommunikation mit dem 20 Jahre alten LaserJet 1020. So gewinnt man Netzwerkkompatibilität UND nachhaltige Funktion über hoffentlich noch viele Jahre.

## Was benötigt man für den CUPS Druckerserver

- Ich habe einen Raspberry Pi genommen. Das Drucksystem CUPS kommt aus der Linux-Welt und ist hier am Besten aufgehoben. Es benötigt auch nicht viele Ressourcen, deshalb reicht ein (gebrauchter) Pi 1 oder 2 völlig aus. Laut KI soll es sogar auf einem Pi Zero gehen. Ich hatte mir für ein paar Euro einen gebrauchten Pi 2 mit 1GB Hauptspeicher über ebay geschossen - völlig ausreichend für dieses Projekt.

<img width="500" height="334" alt="Raspberry_Pi_2_Model_B_v1 1_top_new_(bg_cut_out)" src="https://github.com/user-attachments/assets/1a30d7af-972f-4895-bae0-3d5260ff1164" />

(Bildnachweis: Wikipedia)

- Mich hat immer geärgert, dass der LaserJet nur eine Leuchtdiode für ON hat - keinerlei weitere Anzeigenelemente. So kam mir der Gedanke ein Display zu integrieren für Statusausgaben. Und dann stand mir das Glück zur Seite: in einem Überraschungspaket von AZ-Delivery fand sich ein kleines OLED-Display. Das passte auch von der Bauform perfekt und wird von zwei von der KI generierten Python Skripten angetrieben. Mehr dazu im Verlauf des Wikis.

<img width="500" height="500" alt="091-zoll-oled-i2c-display-128-x-32-pixel-kompatibel-mit-arduino-und-raspberry-pi-454148_1600x" src="https://github.com/user-attachments/assets/efebbc26-bea2-4717-b584-4eb7b3f60e9d" />

[AZ001_A_4-5_DE_B079H2C7WH_162b9ef1-9634-4ee9-9ca8-b399eee76bde.pdf](https://github.com/user-attachments/files/33010200/AZ001_A_4-5_DE_B079H2C7WH_162b9ef1-9634-4ee9-9ca8-b399eee76bde.pdf)

(Bildnachweis: AZ-Delivery)

- Eine KI! Im Verlauf das Projektes hat sich gezeigt, dass das ganze Thema wirklich "hardcore" Druckerspezialfachgebiet ist. Ich habe zwei volle Tage damit verbracht über mehrere Dialoge hinweg allein den Datenfluss zwischen Drucker und CUPS zu analysieren. Der ist nirgendwo so im Detail dokumentiert wie wir es benötigten. Nach der Analyse fand die KI die Lösungen dann ganz schnell. Das war schon faszinierend! Ich spare euch diese Arbeit und ihr könnt einfach die fertigen Python-Skripte herunterladen und installieren. Aber ich werde mir auch erlauben euch ein bisschen zu erklären wie das Ganze funktioniert und zwar auch für diejenigen verständlich die nicht jeden Tag einen Druckerserver aufsetzen.

