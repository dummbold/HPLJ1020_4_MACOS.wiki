# Software

Ich werde die Installation der Software hier nicht bis ins kleinste Detail beschreiben. Wenn ihr da nicht fit seid lasst euch von der KI beraten. Jedoch werde ich auf ein paar Grundlagen und Stolperfallen eingehen die ihr wissen müsst, damit ihr nicht in zeitraubende Sackgassen lauft.

## Installation des Betriebssystems

Der Raspberry Pi nutzt ein eigenes Linux. Ihr müsst zunächst den Raspberry Pi Imager von der Raspberry Homepage auf eurem (Host-)Rechner installieren, die SD Karte am Rechner einstecken und dann den Pi und das System wählen und auf die Karte spielen. Bei meinem Pi 2 war es dieses:

<img width="684" height="484" alt="Bildschirmfoto 2026-10-03 um 17 38 15" src="https://github.com/user-attachments/assets/890caca7-871b-4634-b46f-c094666220df" />

Das System ist bei jedem Modell anders, nur achtet darauf – wie schon geschrieben – dass ihr keinen Desktop installiert. Der ist unnötig.

Ich bin KEIN Shell-Script-Freak sondern Mac-User. Obwohl ich es mal studiert habe ist mir die Shell ein Graus und im Jahr 2026 eigentlich völlig obsolet. Aber die ganze Installation die wir vornehmen läuft nur über die Shell und im Betrieb bringt uns der Desktop gar nichts! Er kostet nur Speicherplatz auf der Karte. Also lasst ihn weg.

Wichtig: aktiviert SSH (nur mit Passwort) bei der Auswahl des Systems, damit ihr über jeden Rechner im Netzwerk auf den Pi zugreifen könnt. Ihr könnt auch gleich das WLAN eintragen, wenn ihr einen WLAN-fähigen Pi nutzt (P3 und höher oder Zero) und diesen über WLAN betreiben wollt.

Die Übertragung auf die Karte dauert ein paar Minuten - habt Geduld!

Dann legt ihr die Karte in den Slot des Raspi und haucht ihm vermittels eines Netzteils Leben ein.

Der Router wird dann eine IP vergeben und ihr könnt euch im Terminal mit:

    ssh username@{IP}

auf eurem Pi anmelden. Der Eingabeprompt ändert sich auf grün und zeigt jetzt nicht mehr den Namen eures Rechners, sondern den eures Pi. Ihr seid drin. Alles weitere passiert hier.

## Installation von CUPS

Lasst euch von der KI erklären was ihr tun müsst! Die gibt euch die kompletten Befehlszeilen aus für Systemupdate und Installation von CUPS.

_**WICHTIG 1:**_

Ihr könnt während der Installation die _hplib_ installieren oder _foo2zfs_. Ersteres ist die offizielle Bibliothek von Hewlett-Packard, die Bibliothek mit dem Namen der sich liest als sei die Katze über die Tastatur gehuscht ist ein GitHub-Projekt. 

➡︎ **Ihr MÜSST ZWINGEND auf dem Raspberry _foo2zfs_ installieren!**

Der Raspi hat einen ARM-Prozessor und _hplib_ ist nicht für ARM kompiliert. Da es kein freies Projekt ist wäre das eine Aufgabe von HP - das haben sie aber nicht gemacht. Falls euch die KI nicht fragt was ihr installieren wollt macht sie darauf aufmerksam. Diese Erkenntnis hat mich mehrere Stunden wertvolle Lebenszeit gekostet! Irgendwann meinte die KI dann so: _"Einige Komponenten von hplib sind nicht für ARM kompiliert. Wir sollten doch besser foo2zfs installieren ..."_ 🤬🤯

Denkt auch daran einen automatischen Start von CUPS einzurichten, damit beim Hochfahren CUPS sofort gestartet wird!

_**WICHTIG 2:**_

Bei jedem Ausschalten verliert der Drucker seine Firmware, die im RAM gespeichert ist. Sobald er wieder Strom bekommt und CUPS ihn erkennt wird sie neu auf den Drucker hochgeladen. Dazu muss diese Firmware aber in CUPS zur Verfügung stehen - sprich: ihr müsst sie aus dem Internet laden und in CUPS speichern. Da die Verzeichnisstrukturen bei euch vielleicht anders sind als bei mir gebe ich euch hier einen Link von dem wir die Firmware bezogen haben:

    https://www.quirinux.org/printers/sihp1020.tar.gz

Es kann natürlich sein, dass dieser Link irgendwann veraltet ist und nicht mehr funktioniert. Aus Copyrightgründen darf ich diese Datei hier nicht zur Verfügung stellen! Sollte der Link nicht mehr funktionieren müsst ihr sie in den Untiefen des Netzes suchen.

Die Archivdatei entpackt sich zu einer _siphp1020.dl_ - das ist die Firmwaredatei. Auf meinem System liegt sie im Verzeichnis:

    /lib/firmware/hp/

## Installation des Display-Treibers

Hier muss ich ein wenig in die Theorie gehen (sofern ich es selbst verstanden habe). Es ist hochkomplex und es hat viele Stunden gekostet es grundlegend zu verstehen. Falls ein Experte das hier liest und einen Fehler findet sagt es mir gerne, damit ich es präzisieren kann.

### Grundlegendes

Ziel: Das Display soll drei Druckerzustände anzeigen

- IDLE: Der Drucker chillt und zeigt dabei ein paar Systeminformationen in einer Laufschrift an.
- DATA: CUPS erhält einen Druckjob und bereitet ihn auf. Das Display zeigt DATA und eine Animation.
- PRINT: Der Druck beginnt. Das Display zeigt PRINT n/m (gedruckte Seiten/#Gesamt) sowie einen Verlaufsbalken.

Um das zu realisieren musste ein Python-Programm entwickelt werden. Es liegt hier im Repo und heißt _oled_status.py_. Dieses Programm müsst ihr auf den Pi übertragen und ihr müsst auch dafür einen Autostart einrichten, damit es genau wie CUPS nach einem Rechnerneustart gleich mit hochfährt.

Ihr könnt auch mit einem Editor wie _nano_ in das Programm hineinschauen und z.B. den Namen des Druckers ändern. Das Script ist nicht kompiliert!

Jetzt müssen wir in die technische Tiefe abtauchen 🤿 :

→ Die Systemwerte die die IDLE-Laufschrift anzeigt (Temperatur etc.) holt sich unser Programm aus dem LINUX-System. Kein Problem!

→ Die Informationen dass ein Druckjob bei CUPS gelandet ist, aufbereitet wird, das Senden der fertigen Seiten an den Drucker beginnt und auch die Gesamtseitenzahl liefert CUPS. Auch die können ohne Probleme von unserem Script abgefischt werden.

→ Als wirklich komplex hat sich die eventgesteuerte Anzeige des Druckvorgangs erwiesen. Wir wollen ja im Display sehen wenn eine Seite fertig gedruckt ist und der Zähler der gedruckten Seiten soll nach oben zählen.

Diese Information erhalten wir aber nicht einfach so über CUPS!

Glaubt mir oder nicht - es war ein zweitägiger Ritt zusammen mit der KI den Datenfluss zwischen CUPS und dem Drucker zu analysieren, bis wir eine Lösung gefunden haben.

Ihr müsst euch vorstellen, dass bei dem gesamten Aufbereitungsprozess mehrere Programme beteiligt sind, die Daten verarbeiten und weiterreichen. Innerhalb dieser Kette wird eine Rückmeldung des Druckers ("Seite fertig") empfangen und verarbeitet. Aber wie kommen wir an diese Information heran?

Die Lösung: wir nutzen quasi einen "man-in-the-middle". Wir haben ein Programm in die Kette gesetzt (_foo2zfs_monitor.py_) das die Daten holt und weiterleitet, aber auch die Information "Seite fertig" extrahiert und unserem Steuerprogramm zur Verfügung stellt. Also quasi ein Postbote, der eine bestimmte Information mitliest. Das sieht grafisch dargestellt so aus:

<img width="1372" height="223" alt="Bildschirmfoto 2026-10-03 um 18 13 33" src="https://github.com/user-attachments/assets/a41445cb-4307-4017-8100-425b96125554" />

Um das zu erreichen müsst ihr dem Druckertreiber klar machen, dass er die Daten an jemand anderen ausliefern soll ... unser Beobachtungsprogramm _foo2zfs_monitor.py_!

### Installation Python

Wichtig ist, dass ihr zunächst die Python-Umgebung auf dem Pi installiert.
Nach der Installation von CUPS könnt ihr auf dem Webbrowser eueres lokalen Rechners über

    {Pi-IP}:631

die Weboberfläche von CUPS erreichen. Die kann nicht viel, aber wenn der Drucker nicht gerade neben dem Computer steht kann sie hilfreich sein.

Aber ACHTUNG: Ihr müsst dazu in der Datei /etc/cups/cupsd.conf folgendes stehen haben:

    Port 631
    # Listen /run/cups/cups.sock

Das zweite Statement kommentiert ihr mit # aus oder löscht es. Nun könnt ihr die Website von CUPS von jedem Rechner in eurem Netzwerk aufrufen:

<img width="512" height="194" alt="Bildschirmfoto 2026-10-03 um 20 21 08" src="https://github.com/user-attachments/assets/33e780b7-3d77-411e-90c7-e87eefd33a1b" />

### Installation der Python Dateien aus diesem Repo

Dann übertragt ihr _oled_status.py_ und _foo2zfs_monitor.py_ auf den Pi. Die KI sagt euch die Befehle und wählt die richtigen Verzeichnisse aus und sie wird euch auch Anweisungen geben, damit ihr die Schreibrechte erhaltet. Auf meinem System ist das Verzeichnis home/pi/.

### Anpassen des Druckertreibers

Ziemlich am Anfang der .ppd für den Drucker (_/etc/cups/ppd/HP_LaserJet_1020.ppd_) findet ihr folgende Zeilen:

    *cupsFilter: "application/vnd.cups-postscript 100 foomatic-rip"
    *cupsFilter: "application/vnd.cups-pdf 0 foomatic-rip"

Diese definieren die Weiterleitung an das Originalprogramm "_foomatic-rip_". Das ersetzt ihr durch ...

    *cupsFilter: "application/vnd.cups-postscript 100 foo2zfs_monitor.py"
    *cupsFilter: "application/vnd.cups-pdf 0 foo2zfs_monitor.py"

... also den Namen unseres "man-in-the-middle". Das war es schon! Den Rest macht dann unser foo2zfs Monitor.

Diese Änderung macht ihr im Editor _nano_ auf dem Pi. Hier könnt ihr zwar Text mit copy&paste einfügen, aber mehr nicht. Ihr müsst den Cursor mit den Pfeiltasten bewegen. Mit Strg-o speichert ihr, mit Strg-x verlasst ihr den Editor! Ist halt alles 1960iger Jahre Unix.

### OPTIONAL: PDF-Aufbereitung langsam oder bricht ab

Wenn CUPS bei PDF-Druckaufträgen im Druckertreiber auf _pdftops-renderer_ hinweist, muss nicht automatisch etwas nachinstalliert werden. Die Meldung empfiehlt einen anderen PDF→PostScript-Renderer, z.B. Ghostscript.

Zunächst müsst ihr prüfen, ob Ghostscript vorhanden ist:

    command -v gs

Wenn ein Pfad ausgegeben wird, für die Druckerwarteschlange Ghostscript auswählen:

    sudo lpadmin -p HP_LaserJet_1020 -o pdftops-renderer-default=gs

(Falls die Warteschlange anders heißt, dann ersetzt _HP_LaserJet_1020_ durch euren Warteschlangennamen. Bei mir hat diese Einstellung geholfen. Zuvor nicht druckbare PDF-Seiten wurden danach problemlos gedruckt ohne Abbruch nach einer Stunde Wartezeit.)

### AirPrint

Damit der Drucker AirPrint kann müsst ihr nichts installieren. Ihr müsst den Drucker über die CUPS Website im Netzwerk freigeben und schauen ob der Avahi-Daemon läuft. Das ist alles. 

Bei mir war es nur ein Häkchen gleich auf der Seite "Verwaltung". Dann lief es. Aber besser ihr checkt die anderen Dinge auch noch.

<img width="518" height="310" alt="Bildschirmfoto 2026-10-05 um 21 05 02" src="https://github.com/user-attachments/assets/b70e82ed-8235-4c96-bab5-67a00fdcb926" />


***

### Wie kommt ihr am einfachsten ans Ziel

Nachdem ihr euch alles durchgelesen habt und immer noch willig seid den HP LaserJet 1020 weiter zu benutzen, ihr aber nicht die Nerven besitzt noch einmal von vorne zu beginnen - dann gebt der KI einfach den Link zu diesem Repo und sagt ihr: "Bitte. Haben will!".

Schreibt gerne ob es geklappt hat.

Viel Spaß!!!


***


Ideen:
 
- ich habe noch keine Fehlerbehandlung mit Meldungen implementiert (z.B. Papier aus oder Stau)
- die Animation von DATA ist noch nicht so toll.
- ich hatte zudem die Idee, über CUPS eine smarte Steckdose anzusteuern, die den Drucker physikalisch einschaltet wenn ein Druckjob kommt und ausschaltet wenn er vorbei ist. Das wäre prinzipiell möglich, würde ein paar Watt StandBy-Strom sparen und hätte sich nach rund einem Jahr amortisiert (bei einer billigen smarten Tuja Steckdose nach DIY-Umbau auf Tasmota). Aber davon habe ich Abstand genommen, weil nach jedem Neustart die Firmware wieder aufgespielt werden muss. Man hätte dadurch vor jedem Druckjob eine Latenz von zusätzlichen 30 Sekunden (mit Sicherheitsreserve) bis der Job loslegt. Da sowohl der Pi als auch der Drucker eh schon recht gemächlich zu Werke gehen erschien mir diese Zeit aber doch als zu lang.
- Sporadisch scheint der LJ seine Firmware zu vergessen (Stromausfall?). An der Frontseite des Pi befinden sich zwei leere Lötbohrungen. Hier könnt ihr einen Taster einlöten falls keiner eingelötet ist. Falls das System mal hängt könnt ihr damit einen Neustart erzwingen.
