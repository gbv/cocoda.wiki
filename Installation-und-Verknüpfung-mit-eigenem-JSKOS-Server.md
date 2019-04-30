### Jskos-Server Installation
    git clone https://github.com/gbv/jskos-server.git
    cd jskos-server
    npm install -g

### Datenimport des RVK-Schemas
	jskos-import schemes https://coli-conc.gbv.de/rvk/api/voc

### Server starten
    npm run start
Läuft nun unter localhost:3000.
Unter localhost:3000/voc ist das heruntergeladene Schema.

### Cocoda-Server Installation
	git clone git@github.com:gbv/cocoda.git
	cd cocoda
	npm install

Im Ordner config/cocoda.default.json:

### cocoda.default.json editieren
Bei der [RVK] "baseUrl": "//coli-conc.gbv.de/rvk/api/",
den Inhalt löschen und durch "http://localhost:3000/", ersetzen.

    {
      "notation": ["RVK"],
      "prefLabel": {
        "de": "Regensburger Verbundklassifikation"
      },
      "baseUrl": "http://localhost:3000/",
      "provider": "ConceptApi",
      "priority": 2
    },

Dann:
	
	npm run dev

Wenn man nun die URL "localhost:8080" eingibt, wird man auf ein lokales Cocoda-Tool weitergeleitet. Danach klickt man auf RVK und beim Scheme Detail unten auf das < / > Zeichen. Nun wiederum unten auf API URL klicken und man wird zu "http://localhost:3000/voc?uri=http%3A%2F%2Furi.gbv.de%2Fterminology%2Frvk%2F" weitergeleitet.