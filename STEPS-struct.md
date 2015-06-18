Das steps struct hält jeweils einen Schrit d Programm ablaufes. Es besteht aus drei Werten:

* `type`; Hält die Art des steps, das können sein
   * init: Die Flüssigkeit wird auf die gegebene Starttemperatur gebracht bevor der User den Vorgang starten kann
   * wait: Der controller hält die angegebene Zeit die vorgegbene temperatur
   * heat: Der controller erhöht die Temperatur auf den angegeben Wert.
   * end: Die abarbeitung des rezepts ist beendet
* `temp`: Die temperatur die erreicht/gehalten werden soll
* `minute`: _Wird nur für type wait verwendet_: gibt die Zeit an die die ebenfalls eingestellte Temperatur gehalten werden soll.

