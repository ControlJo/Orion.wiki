# Firmware Update
1. prüfen ob passende [arduino Library](https://github.com/tinymovr/Tinymovr-arduino/releases) vorhanden ist ansonsten update **NICHT** machen
1. neueste [Firmware](https://github.com/tinymovr/Tinymovr/releases) herunterladen (...upgrade.bin datei)
1. tinymovr über den CANine mit dem PC verbinden
1. cmd command `tinymovr` ausführen um die tinymovr[GUI] zu starten
1. tm_node Nummer notieren
1. Häckchen in der GUI bei `dfu_mode` setzen
1. cmd command `tinymovr_dfu --node_id=1 --bin="DOWNLOAD_PFAD\...upgrade.bin"` (node_id durch notierte tm_node Nummer ersetzen und DOWNLOAD_PFAD\...upgrade.bin mit tatsächlichem Dateipfad ersetzen)

![CANine](https://github.com/ControlJo/Orion/blob/main/.github/Wiki/images/CANine.png)
CANine