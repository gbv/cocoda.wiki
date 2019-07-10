### Vorraussetzungen

- Installation von [Wikidata-JSKOS](https://github.com/gbv/wikidata-jskos)
- Ein Account bei WikiMedia(Wikidata, Wikipedia etc.)

## JSKOS-Mappings in Wikidata aktualiseren.

1. Als erstes benötigt man ein JSKOS-Mapping, dies kriegt man von Cocoda, indem man im Mapping-Browser rechts auf das `i`(sow mapping details) klickt. Nun unten rechts auf das </>-Zeichen und von dort aus downloaden.

2. Nun muss man mit dem Befehl `wdjskos i mapping.json > wikidata.json` ein Wikidata-JSON-Item erstellen.

3. Dieses Item hat aber unnötige Felder, also vereinfachen wir es.

**Normal:**
~~~json
{
  "id": "Q2329",
  "claims": {
    "P5748": {
      "mainsnak": {
        "snaktype": "value",
        "property": "P5748",
        "datavalue": {
          "value": "35",
          "type": "string"
        },
        "datatype": "external-id"
      },
      "id": "Q2329$C356FED2-43A3-4448-AE8E-AAD4EA0E0231"
    }
  }
}
~~~

**Vereinfachung:**
~~~json
{
  "id": "Q2329",
  "claims": {
    "P5748": {
      "value": "35",
      "id": "Q2329$C356FED2-43A3-4448-AE8E-AAD4EA0E0231"
    }
  }
}
~~~

4. Mit dem Befehl `wd edit-item ./wikidata.json` wird der Inhalt der JSKOS-Datei nach Wikidata übertragen.