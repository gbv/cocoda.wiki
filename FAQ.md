
## How do I update an existing vocabulary?

First, find out which data source the vocabulary (aka *concept scheme*) is embedded from into your Cocoda instance. The source is shown in the vocabulary details card. Update the vocabulary in the corresponding data source or contact the maintainer of its registry to do so.

## How to import new vocabularies

*A detailed description in German [is available here](https://github.com/gbv/cocoda/wiki/Integration-neue-Vokabulare-in-Cocoda)*

Vocabularies need to be made available via a HTTP API to be used in Cocoda. There are several ways to do so:

1. Convert the vocabulary into [JSKOS] format and import it into an instance of [jskos-server]. You can run your own instance of jskos-server or ask VZG to import the vocabulary into their public database. 

2. Make the vocabulary available in a system that is supported by a Cocoda [provider]. By now only [Skosmos] provider has been implemented.

3. Implement core functionality of JSKOS API (see [jskos-server]) to wrap access to a vocabulary on a server. See [wikidata-jskos] for an example.

5. Implement a custom Cocoda [provider] to wrap access to a vocabulary in the client. See Skosmos provider in [cocoda-sdk] for an example.

For converting into JSKOS format some tools exist, but any programming language can be used:

* [jskos-convert](https://github.com/gbv/jskos-cli#jskos-convert) to convert from CSV
* [skos2jskos](https://metacpan.org/pod/skos2jskos) to convert from SKOS
* [mc2skos](https://pypi.org/project/mc2skos/) to convert from MARC21

Please use [jskos-validate] to make sure the resulting data is actually  
In practice each conversion may require some manual adjustment because of subtle differences in data formats. VZG may help if needed.

[cocoda-sdk]: https://github.com/gbv/cocoda-sdk
[wikidata-jskos]: https://github.com/gbv/wikidata-jskos
[Skosmos]: https://github.com/NatLibFi/Skosmos
[providers]: https://github.com/gbv/cocoda-sdk#providers
[provider]: https://github.com/gbv/cocoda-sdk#providers
[JSKOS]: https://gbv.github.io/jskos/jskos.html
[jskos-server]: https://github.com/gbv/jskos-server
[jskos-validate]: https://github.com/gbv/jskos-cli#jskos-validate