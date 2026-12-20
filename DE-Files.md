[Home](https://github.com/Erdnuss3003/helenatrix/wiki/Home) · [English](https://github.com/Erdnuss3003/helenatrix/wiki/EN-Files) · [v0.9.0.4](https://github.com/Erdnuss3003/helenatrix/tree/v0.9.0.4)

# Dateimanager und Speicher

![Dateimanager und Speicher](https://raw.githubusercontent.com/wiki/Erdnuss3003/helenatrix/images/de-files.png)

1. Unter Dateien → Storages verwalten eine eindeutige, dauerhafte ID wie firmware, einen Anzeigenamen und eine Beschreibung vergeben. Regeln und Konten verweisen auf die ID, die Auswahl zeigt den Namen.

2. Ein Verzeichnis **im Container** angeben. Bestehende Ziele /app/storage, /app/uploads oder /app/ftp nutzen oder einen eigenen Ordner unter /app/external-storage bereitstellen. Zugriff des Dienstkontos prüfen. Ein Hostpfad ist kein Containerpfad.

3. Storage aktivieren. Schreibschutz verhindert Änderungen; Überschreiben erlaubt Ersetzen auf beschreibbaren Zielen. 0 GiB bedeutet kein Storage-Limit, nicht unbegrenzten Plattenplatz. Storages und Regeln gemeinsam speichern.

4. Oberhalb von Upload das Ziel wählen. Eine harmlose Datei ablegen oder per Klick auswählen. Nach dem Aktualisieren Namen und Größe prüfen. Das Formular zeigt 1 GB pro Datei an; ein vorgeschalteter Proxy kann früher begrenzen.

Vor Umbenennen, Löschen oder Pfadwechsel geplante Abrufe und Kontenverzeichnisse prüfen. Dateien sichern, Schreibzugriffe pausieren und Inhalte am neuen Ort kontrollieren. Eine Pfadänderung nicht als Datenumzug voraussetzen.


## Speicher für eingehende Dateien

![Speicher für eingehende Dateien](https://raw.githubusercontent.com/wiki/Erdnuss3003/helenatrix/images/de-storage.png)

Vergib eine eindeutige ID, etwa eingang, und einen Anzeigenamen. Wähle einen persistent eingebundenen Pfad. Für neue Dateien ohne Ersetzen bestehender Dateien lasse Schreibschutz und Überschreiben ausgeschaltet. Speichere, wähle den Speicher oben aus und lade eine kleine Testdatei hoch. Prüfe Dateiname und belegten Platz nach dem Aktualisieren.

---

[Ports und HTTPS](https://github.com/Erdnuss3003/helenatrix/wiki/DE-Network) · [Zugriffsregeln und erster Transfer](https://github.com/Erdnuss3003/helenatrix/wiki/DE-ACL)
