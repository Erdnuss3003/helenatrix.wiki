[Home](https://github.com/Erdnuss3003/helenatrix/wiki/Home) · [English](https://github.com/Erdnuss3003/helenatrix/wiki/EN-Files) · [v0.9.0.4](https://github.com/Erdnuss3003/helenatrix/tree/v0.9.0.4)

# Dateimanager und Speicher

![Dateimanager und Speicher](https://raw.githubusercontent.com/Erdnuss3003/helenatrix/5f28649a21b9f933df9b9e30e233ec07faba7776/docs/screenshots/files.png)

1. Unter Dateien → Storages verwalten eine eindeutige, dauerhafte ID wie firmware, einen Anzeigenamen und eine Beschreibung vergeben. Regeln und Konten verweisen auf die ID, die Auswahl zeigt den Namen.

2. Ein Verzeichnis **im Container** angeben. Bestehende Ziele /app/storage, /app/uploads oder /app/ftp nutzen oder einen eigenen Ordner unter /app/external-storage bereitstellen. Zugriff des Dienstkontos prüfen. Ein Hostpfad ist kein Containerpfad.

3. Storage aktivieren. Schreibschutz verhindert Änderungen; Überschreiben erlaubt Ersetzen auf beschreibbaren Zielen. 0 GiB bedeutet kein Storage-Limit, nicht unbegrenzten Plattenplatz. Storages und Regeln gemeinsam speichern.

4. Oberhalb von Upload das Ziel wählen. Eine harmlose Datei ablegen oder per Klick auswählen. Nach dem Aktualisieren Namen und Größe prüfen. Das Formular zeigt 1 GB pro Datei an; ein vorgeschalteter Proxy kann früher begrenzen.

Vor Umbenennen, Löschen oder Pfadwechsel geplante Abrufe und Kontenverzeichnisse prüfen. Dateien sichern, Schreibzugriffe pausieren und Inhalte am neuen Ort kontrollieren. Eine Pfadänderung nicht als Datenumzug voraussetzen.


---

[Ports und HTTPS](https://github.com/Erdnuss3003/helenatrix/wiki/DE-Network) · [Zugriffsregeln und erster Transfer](https://github.com/Erdnuss3003/helenatrix/wiki/DE-ACL)
