Welcome to the pyrostepper wiki!

**Safety First! Sicherheit geht vor!**

_Falls du diese Projekt nachbauen willst, beachte immer die Sicherheit! Prüfe deine Anlage, ob sie so reagiert, wie sie soll. Testen, testen, testen und nochmals testen!_

### Vorgeschichte

Vor einigen Jahren ging mit das gehörig auf den Pinsel, in der Silvetsernacht immer eine Batterie nach der anderen zu zünden: 
Karton aufreissen, Zündschnur suchen und auspacken, nach vorne rennen und Batterie hinstellen, wieder Zündschnur suchen, Feuerzeug rauskramen, wieder Zündschnur suchen und anzünden, zurückrennen und dann endlich die Feuerwerksbatterie geniessen. Und wieder von vorn. 
Bei 15 oder 20 Batterien (Ja ich bin ein Feuerwerksliebhaber) ging mir das also so auf den Geist, sodass ich meine Programmierkentnisse beim Arduino und meine Eletkrotechnikkenntnisse ebenso auspackte und mal wieder ein Arduino Projekt an den Start brachte.

Mittlerweile hat sich die Anlage im vierten Jahr (2023) als sehr zuverlässig erwiesen, sodass ich das Projekt hier auf GitHub veröffentliche.

### Verwendet habe ich:

* einen Arduino Uno
* 3 Platinen mit 8 Relais für die Zündungen (für die Galvanische Trennung)
* die insgesammt 24 Relais werden mit frei hintereinandergeschalteten 74HC595 Shift Registern angesprochen
* Dazu ein zweites Schieberegister, um eine 7-Segementanzeige anzusteuern
* 24 LEDs als kleine Info, (die LEDS sind Parallel zu den Scheiberegistern der Relais geschaltet und nicht separat)
* Dieses Jahr habe ich dann ein LCD Display (4 Zeilen a 20 Zeichen) per I2C integriert
* Sowie 5 Taster, die für die Programmierung der einzelnen Sequenzen vorhanden sind. (Angeschlossen an einem Analogeingang mittels Widerstandsnetzwerk - klassisch halt)
* Die Zeiten für die Sequenzen werden im Eeprom des Arduino gespeichert.
* Dazu habe ich noch den Resettaster des Arduino nach Aussne gelegt, da das Display bei ANachluss der Powerbank nicht immer direkt startet. 
Mittels eines Kippschalters starte das fuerwerkprogramm (oder ber Kippschalter wieder aus)
* Für die Sicherheit habe ich die Betriebsspannung der Relaisplatinen separat geschaltet, da die Schieberegister bei EInschalten einen Ungenauen Zustand haben und die Relaus somit vorzeitig anzehen könnten. Also erst die Relais anschalten, wenn der Arduin im Betrieb ist.
* Und zum zusätzlichen Schutz habe ich die Zündspannung für die elektrischen Zünder noch mal mit einem separtem Schalter abgesichert.

## Schaltungen

## Bilder
