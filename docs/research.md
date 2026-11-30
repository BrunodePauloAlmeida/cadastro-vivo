# Research

Checked on 30 November 2026, before the first session, because the workspace desktop has no internet.

## House numbering rules in Brazil

- There is no single national rule; each city sets its own. São Paulo's published rule is metric: the number is the distance in metres from the start of the street to the building's entrance, even numbers on the right side and odd on the left, and the start of the street is the end nearest the city's zero milestone (Praça da Sé).
- Rio does not necessarily follow the metric rule. In a 2014 OpenStreetMap Brazil mailing list thread, contributors state that Rio's numbering does not follow distance, while still expecting numbers to increase along the street.
- Consequence for this project: the rule checker enforces what can be verified from the data itself (numbers increase along a segment, parity is consistent per side, ranges per side do not overlap) and treats metric distance only as a hint for interpolation, not as a rule. Which end is the start, and which side is even, is read from the registry's own address ranges per side.
- Open question: Rio's own legal rule for numbering, and for numbering vilas and passages. The City offers a "Certidão de Histórico de Revisão de Numeração" service, which shows numbering is revised and recorded, but the rule text was not found today.

Sources: Prefeitura de São Paulo, Gestão Urbana, "Conheça as regras para concessão de numeração de imóvel"; OpenStreetMap talk-br mailing list, "Numeração de ruas" (March 2014); carioca.rio, "Certidão de Histórico de Revisão de Numeração".

## Favelas in the 2022 census

- Rocinha remains the most populous favela in Brazil, with 72,021 residents in the 2022 census. Brazil had 12,348 favelas and urban communities.
- In 2022, 19.2% of Brazil's favela residents (3.1 million people) lived on street segments reachable only by motorcycle, bicycle or on foot, against 1.4% outside favelas.
- Among the 20 most populous favelas, Rocinha had the highest share of residents on such segments: 81.9%. Rio das Pedras had 71.5%.
- Consequence: in favelas, the address network is mostly alleys and stairways, which the street registry marks with `sentido_unico = N`. Stage 3 builds addresses on that network, not on the car network.

Sources: Agência Gov, "Rocinha continua sendo a maior favela do Brasil" (November 2024); Agência Gov, "Quase 20% dos moradores de favelas viviam em ruas sem acesso a carros, ônibus e caminhões" (December 2025).

## Road network conflation

- Hacar and Gökgöz (ISPRS International Journal of Geo-Information 8(2):81, 2019) match road networks in stages, from the most similar candidate pairs to the least, with scores instead of one threshold. Their measures: Hausdorff distance, orientation in 45° classes, sinuosity, mean perpendicular distance, triangle edge lengths from a TIN of line centroids, and a modified degree of connectivity. Certain matches become control points for a rubber-sheet transformation before matching continues.
- They report that precision is generally higher than recall, that results differ by road pattern (grid, tree, hybrid), and a weighted correctness of 91.1% on a large test area.
- Consequence: matching here is staged and scored, uses topology as well as geometry, and is evaluated per road pattern, since Rio has grids (Centro, Copacabana), trees (favelas, hillside streets) and mixes.

Sources: Hacar and Gökgöz, "A New, Score-Based Multi-Stage Matching Approach for Road Network Conflation in Different Road Patterns", ISPRS IJGI, 2019 (mdpi.com).

## OpenStreetMap license

- OSM data is under the Open Database License (ODbL). Data that adapts, corrects or extends OSM is a Derivative Database and must stay under the ODbL if made public. A Collective Database, with OSM next to independent databases, is not a Derivative Database.
- A Produced Work (a map image, a tile service) may use any terms, but needs attribution ("© OpenStreetMap", ideally linked to openstreetmap.org/copyright), and on request the OSM data or derivative databases used must be offered.
- Use inside an organisation is generally not public use.
- Consequence: the conflation output that mixes OSM and city data is kept out of git and treated as an ODbL derivative database; the "missing" reports are kept as references to IDs on each side. The FAQ is not legal advice; this stays an open decision for any public release.

Sources: OpenStreetMap Foundation, "Licence and Legal FAQ".

## Address interpolation

- OpenStreetMap marks interpolated address ranges with `addr:interpolation`, whose values are `all`, `even`, `odd` and `alphabetic`. This matches the registry's per-side ranges (even start and end, odd start and end), which is the basis for interpolating a number along a segment.

Sources: OpenStreetMap Wiki, "Key:addr:interpolation".
