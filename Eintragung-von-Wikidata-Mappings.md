Die direkte Bearbeitung von Mappings in Wikidata ist bislang noch nicht mit Cocoda möglich. Als Workaround funktioniert folgendes Vorgehen, das in Zukunft vereinfacht werden soll:

### Voraussetzungen

- Installation des Kommandozeilenprogramms `wdjskos` (siehe [wikidata-jskos](https://www.npmjs.com/package/wikidata-jskos)) in Version 0.2.3 oder höher:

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

## Notizen

- Wir könnten [wikidata-edit](https://github.com/maxlath/wikibase-edit) nutzen, um ein Claim zu speichern. Dies wird auch von wikidata-cli genutzt (siehe [hier](https://github.com/maxlath/wikibase-cli/blob/master/lib/edit/edit_command.js)).
- Die Implementierung mit wikidata-edit sieht auf den ersten Blick sehr einfach aus. Die Frage ist noch, wie genau wir die Tokens der User speichern. Wenn sie im JWT gespeichert sind, dann hätten auch Cocoda sowie jeder Dienst, der Authentifizierung nutzt, Zugriff auf die Tokens des Users (sollte kein Problem sein, da die Tokens nur in Zusammenhang mit Consumer Token/Secret nutzbar sind). Darüber hinaus braucht man für eine Authentifizierung bei wikidata-edit via OAuth auch noch Consumer Token/Secret, d.h. die müssten dann bei wikidata-jskos hinterlegt werden, um zusammen mit den User-Tokens zur Authentifizierung genutzt zu werden.
