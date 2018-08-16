# TaskGen
Der Aufgaben-Generator für moziloCMS

## Funktionalität
Das TaskGen Plugin generiert zufällig unterschiedliche Aufgaben, basierend auf vorheriger Konfiguration.
TaskGen wurde als Web-App von devmount entwickelt und befindet sich unter folgender URL:  
http://taskgen.devmount.de

## Vorraussetzungen
Folgende Vorraussetzungen sind für das TaskGen Plugin notwendig:
- moziloCMS ab Version 2.0

## Download
[TaskGen-master.zip](https://github.com/devmount-mozilo/TaskGen/archive/master.zip) [~91 KB]

## Installation

#### moziloCMS Installer
Das Plugin kann im moziloCMS Backend unter _Plugins_ installiert werden. Dazu die gepackte Plugindatei auswählen (.zip-Datei mit exakt dem gleichen Namen wie das Plugin selbst) und mit _Install_ bestätigen. Das jetzt aufgeführte TaskGen Plugin kann nun aktiviert und konfiguriert werden.

#### Manuell
Zur manuellen Installation des Plugins, wird ein Serverzugang wie FTP oder SSH benötigt.
- Die .zip-Datei entpacken und den Ordner TaskGen in das Pluginverzeichnis: `<moziloroot>/plugins/` von Mozilo hochladen.
- Ordner- und Dateirechte (chmod) auf 777 für Ordner und 666 für Dateien setzen.
- Im Backend unter Plugins das jetzt aufgeführte TaskGen Plugin aktivieren und die gewünschte Konfiguration setzen.

## Pluginsyntax

    {TaskGen}

Zeigt das Konfigurations-Formular und die generierten Inhalte des TaskGen Plugins an.

## Administratoreinstellungen
Für dieses Plugin sind keine Administratoreinstellungen verfügbar.

## Beispiel

    {TaskGen}

Ausgabe:

![taskgen](https://cloud.githubusercontent.com/assets/5441654/24479907/e44df85a-14e1-11e7-8757-c615037fb146.gif)

## Lizenz
Das Plugin steht unter der GNU General Public License (GPL) v3, oder frei nach Wahl jede folgende Version. Jegliche Hinweise auf Autor und Urheber müssen erhalten bleiben.

## Sonstiges

#### Sprachen
- Frontend: Deutsch, Englisch
- Backend: Deutsch, Englisch

---

Falls dir dieses Plugin gefällt — ich freue mich immer über eine kleine Unterstützung:

<p align="center">
  <a href="https://www.buymeacoffee.com/devmount" target="_blank">
  <img alt="Spendiere mir einen Kaffee" title="Spendiere mir einen Kaffee" src="https://user-images.githubusercontent.com/5441654/44213163-60a91100-a16d-11e8-9d5d-7d862cae7b7c.png">
  </a>
</p>