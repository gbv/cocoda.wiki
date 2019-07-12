Die direkte Bearbeitung von Mappings in Wikidata ist bislang noch nicht mit Cocoda möglich. Als Workaround funktioniert folgendes Vorgehen, das in Zukunft vereinfacht werden soll:

### Voraussetzungen

- Installation des Kommandozeilenprogramms `wdjskos` (siehe [wikidata-jskos](https://www.npmjs.com/package/wikidata-jskos)):

      npm install -g wikidata-jskos

- Installation des Kommandozeilenprogramms `wd` (siehe [wikidata-cli](https://www.npmjs.com/package/wikidata-cli)):

      npm install -g wikidata-cli

- Ein Wikimedia-Account (Wikidata, Wikipedia etc.)

## JSKOS-Mappings in Wikidata aktualieren oder neu eintragen

1. Als erstes wird ein Mapping im JSKOS-Format benötigt. Dies kann in Cocoda angelegt und heruntergeladen werden, indem im Mapping-Browser rechts auf das `i` ("show mapping details") geklickt wird. Nun unten rechts auf das `</>`-Zeichen klicken und von dort aus den JSKOS-Datensatz downloaden, beispielsweise in eine Datei mit dem Namen `mapping.json`.

2. Nun mit dem Befehl `wdjskos mapping-item mapping.json > wikidata.json` das JSKOS-Format in Wikidata-JSON umwandeln.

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

*Bislang ist die Konvertierung nur mit BK und GND getestet, bei RVK gibt es noch einen Bug aufgrund der Kodierung von Leerzeichen in URIs*

**Mit dem Befehl `wdjskos mapping-item mapping.json -i > wikidata.json` kann es als vereinfachte Form dargestellt werden. Dies ist auch nötig, der dritte Schritt wird somit ermöglicht.**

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



3. Mit dem Befehl `wd edit-item wikidata.json` wird das Mapping in `wikidata.json` in Wikidata eingetragen. Sofern das Mapping keine vorhandene `id` hat, wird ein neues Wikidata-Statement angelegt (**Vorsicht Duplikate!**), ansonsten wird ein vorhandenes Statement geändert.