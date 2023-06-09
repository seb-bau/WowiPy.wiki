Diese Dokumentation befindet sich aktuell im Aufbau.

### Allgemeines zur Benutzung
#### Beschreibung des Projektes
Dieser Python-Wrapper sorgt für die Abtrahierung der OPENWOWI-API für Wowiport, um sich bei der Erstellung von neuen Projekten, die auf der API aufbauen auf die eigentlichen Funktionen kümmern zu können. Als zusätzliche Unterstützung kann auf TypeHints innerhalb der IDE sowie auf Caching-Mechanismen zugegriffen werden.

#### Voraussetzungen
* Python ab Version 3.6
* Wowiport-Instanz mit freigeschalteter OPENWOWI-Schnittstelle
* API-Key mit entsprechenden Berechtigungen
* Benutzername und Kennwort eines Benutzers (keine speziellen Berechtigungen erforderlich)

#### Caching-Mechanismen
Das Limit für Abfragen datenintensiver Endpunkte bei OPENWOWI liegt derzei bei 100 Einträgen. Benötigt Ihr Projekt Zugriff auf alle Daten dieses Endpunktes, müssten diese bei jedem Lauf abgerufen werden, was zeitintensiv werden kann. Stattdessen kann, je nach Bedürfnis und Aktualität der Daten, ein Cache aufgebaut werden, der entweder die Laufzeit der Instanz überdauert oder auf die Festplatte geschrieben und wieder gelesen werden kann. Über diesen Weg kann eine Objektliste vorgehalten werden, ohne Endpunkte von OPENWOWI zu belasten.  
Beispiel:  
Es gibt Stammdaten, die nicht täglich aktualisiert werden müssen - die wenigsten Unternehmen werden täglich ein Gebäude fertigstellen. Die Caching-Mechanismen ermöglichen es so z.B. den gesamten Bestand vorzuhalten, der dann ggf. wöchentlich oder monatlich aktualisiert werden kann.

#### IDE TypeHints
Wenn Sie eine IDE (z.B. PyCharm oder MS Visual Studio Code) verwenden, werden die entsprechenden Eigenschaften und Methoden einer Klasse direkt  
während der Entwicklung angezeigt, ohne dass die Namen der Eigenschaften bekannt sein müssen.
Beispiel:
![grafik](https://github.com/seb-bau/WowiPy/assets/1752429/03ad80d7-c836-4e66-a477-de7abf570a65)
