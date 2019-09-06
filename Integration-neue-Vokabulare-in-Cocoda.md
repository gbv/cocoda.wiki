Diese Anleitung soll eine kurze, allgemeine Übersicht darüber geben wie neue Vokabulare in das Mapping-Tool Cocoda integriert werden können. Die Details der Umsetzung einzelner Schritte hängen dabei vom jeweiligen Vokabular ab.

## Schritt 1: Vokabular identifizieren und beschreiben

Zuerst sollte überprüft werden, ob das neue Vokabular bereits in [BARTOC](https://bartoc.org/) und in der [kos-registry] (https://github.com/gbv/kos-registry) eingetragen ist. Ist dies nicht der Fall, müssen Angaben zum Vokabular zumindest in der Datei `kos.yml` ergänzt werden. Insbesondere folgende JSKOS Concept Scheme Felder sind notwendig:

* uri
* prefLabel
* notation
* namespace oder uriPattern
* notationPattern

Bei Verwendung einer eigenen jskos-server Instanz reicht auch die Vokabularbeschreibung lokal zu halten.

## Schritt 2: Vokabular-Daten analysieren

(…hier ein paar Tools nennen die dabei helfen und Datenformate auflisten...)


## Schritt 3: Vokabular-Daten nach JSKOS konvertieren

3.1.1  Wenn das beteiligte Vokabular existiert, weiter mit 3.2
oder
3.1.2  Wenn das beteiligte Vokabular nicht existiert muss es von BARTOC oder kos.yaml nach  cocoda.json kopiert werden.

3.2 Konvertierung mit den unten genannten Tools nach JSKOS

3.3  Damit die Konvertierung zu einem späteren Zeitpunkt wiederholt werden kann, empfiehlt es  sich die einzelnen Konvertierungsschritte (Herunterladen, Datenbereinigung, Umwandlung  nach KOS…) in einer Makefile einzutragen. 

## Konvertierung Datenformate

### Convert from CSV

- CSV → jskos-convert (https://github.com/gbv/jskos-tools) → JSKOS
Als Feldtrenner muss Komma (“,“) verwendet werden. Zusätzliche Leerzeichen um Feldinhalte sind nicht erlaubt
Aufpassen dass führende Nullen beim Export nach CSV nicht verloren gehen
Die Feldnamen in der ersten Zeile müssen den bekannten JSKOS-Feldnamen entsprechen („notation“, „prefLabel“...)

### Convert from MARCXML
- MARCXML → mc2skos (https://github.com/scriptotek/mc2skos) + 
  jq (https://stedolan.github.io/jq/) → JSKOS

### Convert from RDF/SKOS
- RDF/SKOS → skos2jskos (https://github.com/gbv/skos2jskos) → JSKOS


## Schritt 4: Konvertierte Vokabular-Daten kontrollieren

4.1 Wenn alles vorhanden ist sollte man die Daten manuell betrachten und jskos-validate laufen  lassen, um JSON-Fehler ausfindig zu machen.

Die Skripte jskos-concept-metrics.sh und jskos-mapping-metrics.sh liefern Statistiken und Metriken und funktionieren mit .json und .ndjson Dateien.
…

4.2 Wenn bei der Kontrolle der konvertierten Vokabulardaten Unstimmigkeiten auftreten, muss  die Konvertierung angepasst werden (Schritt 3 und 4).

## Schritt 5: Vokabular in lokale Cocoda-Instanz übernehmen

5.1 jskos-import --indexes, jskos-import schemes Path, jskos-import concepts Path, jskos- import concordances Path

5.2 lokale Instanzen von jskos-server und Cocoda starten um Funktionalität zu überprüfen

## Schritt 6: Vokabular in öffentlichen jskos-server übernehmen

Nach Rücksprache mit der VZG kann das Vokabular in den [zentralen jskos-server](https://coli-conc.gbv.de/api/) übernommen werden, so dass es automatisch in Cocoda nutzbar ist. Für Testzwecke kann auch [der Entwicklungsserver](https://coli-conc.gbv.de/dev-api/) verwendet werden.

Alternativ kann auch eine eigene jskos-server-Instanz und eine eigene Cocoda-Instanz aufgesetzt werden.

