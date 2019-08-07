Die Wiener Fachdatenbank Ardiadne verwendet ein eigenes Schlagwortsystem deren Normdatensätze in einer Aleph-Datenbank verwaltet werden. Zur Verwendung von Cocoda mit diesen Normdaten müssen die Datensätze in JSKOS Concepts konvertiert werden. Außerdem ist ein Eintrag zum Schlagwortsystem selber als JSKOS Concept Scheme notwendig.

### Vorarbeiten zur Konvertierung

Konvertierung von Aleph Sequential/ASEQ-Format in eine JSON-basierte Repräsentation:

~~~
$ zcat ariadne_norm.txt.gz | catmandu convert MARC --type ALEPHSEQ to JSON --line_delimited 1 > ariadne_norm.ndjson
$ gzip ariadne_norm.ndjson
~~~

~~~
$ zcat ariadne_norm.ndjson.gz | jq ._id | sort | uniq -d
"004326009"
"005003258"
~~~

Zwei Datensatz-Ids sind doppelt. Ansonsten lässt sich die ID als Basis für Konzept-URIs verwenden. Eine geeignete Basis-URI wäre <http://uri.gbv.de/terminology/ariadne-sar/>.
