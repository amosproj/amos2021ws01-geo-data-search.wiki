This page gives an overview of how to use the Geo Data Search application after it is built (see [Build Documentation](https://github.com/amosproj/amos2021ws01-geo-data-search/wiki/Build-Documentation)).

# Instructions
1. Open [http://localhost:8080](http://localhost:8080) on your local machine
2. Insert your query into the search bar (see the [Example Queries section](https://github.com/amosproj/amos2021ws01-geo-data-search/wiki/User-Documentation#example-queries) below for possible inputs).
* Click on "About" to get information about versions


### Example Queries
* Zeige mir Berge in Berlin mit einer Höhe von maximal 100 m
* Wie komme ich von Essaouira nach Ourzazate?
* Plane mir eine Route von Berlin nach Paris mit Stromtankstellen
* Gibt es hohe Hügel in Garmisch-Partenkirchen
* Route von Cannes nach Nizza ohne Mautstraßen

### Tips for better results
#### General
- Check input for spelling errors (even capitalization or lower case of the first letter of a word can have an impact)
- use synonyms if possible
- see [list with known bugs](https://github.com/amosproj/amos2021ws01-geo-data-search/wiki/Known-Bugs) to bypass some errors

#### Lengths and Heights
- For length specifications, it must be defined whether a length specification describes a length or a height, e.g.
    - for heights: `...mit einer Höhe von mindestens 500m` , `...mit einer Lage über 1000m`
    - for lengths: `...mit einer Länge von 20km`
- If no unit is specified, it is assumed that a specification was made in kilometers.
> Note: Currently, not all requests are supported by Backend, but length specifications are at least recognized by the given formulations.

#### Toll Roads
- By default, toll roads are not explicitly bypassed, i.e. toll roads are included when searching for a route.
- Toll roads can be avoided by using phrases like `kostenfreie Route von A nach B`, `Route von A nach B ohne Gebühren`, `Zeige Strecken von A nach B und umgehe Mautstraßen`
- When performing searches such as `Plane mir eine Route von A nach B mit Maustellen`, toll roads are included in the search results

#### Charging Stations
- By default, the system does not search for routes with charging stations.
- Inputs that exclude charging stations, such as `Route von A nach B ohne Ladestationen`, are treated like requests that do not explicitly mention charging stations.
- It is possible to search for charging stations on a route by using phrases that include charging stations, e.g. `Weg von A nach B mit E-Tankstellen`, `Plane eine Route von A nach B mit Ladesäulen`