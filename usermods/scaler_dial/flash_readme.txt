WLED Scaler Dial - Firmware fuer das Nextion ONX2424G013

Dateien
  WLED_*_ScalerDial.bin   komplette Firmware (Update per WLED-Oberflaeche: Einstellungen > Sicherheit & Updates > Manuelles OTA)
  scaler_dial_update.bin  dieselbe Firmware (Name ohne Versionsnummer)
  bootloader.bin, partitions.bin  nur fuer das erste Aufspielen per USB

Erstes Aufspielen per USB (Dial an den PC, Web-Flasher z. B. https://espressif.github.io/esptool-js/):
  0x0      bootloader.bin
  0x8000   partitions.bin
  0x10000  scaler_dial_update.bin

Danach: mit dem WLAN "WLED-AP" verbinden (Passwort wled1234), eigenes WLAN eintragen,
unter LED-Einstellungen einen Ausgang "DDP RGB (network)" mit der Adresse der Hauptsteuerung anlegen.
