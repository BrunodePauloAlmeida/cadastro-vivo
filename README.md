# Cadastro Vivo

**A city address authority for Rio de Janeiro: find and repair errors in the master street and address data, conflate it with OpenStreetMap, give addresses to the favelas that have almost none, and geocode the messy addresses people actually write.**

Rio publishes its master data openly: 132,000 street segments, 785,825 address points and almost a million lots. It is good data with the faults every large registry has. Some segments end a few metres short of the street they should meet. Part of the Joá viaduct is missing, so the network has a gap where cars drive every day. House numbers run backwards along a block, or an even number sits on the odd side. An address point lands in the neighbouring lot, two lots overlap, a segment is filed under the wrong bairro. And the informal city is nearly blank: Rocinha, the largest favela in Brazil, has 5 address points.

Cadastro Vivo is meant for the people who maintain or depend on that registry: city data teams, utilities and delivery services that need an address to become a point, and residents of places that have no official address at all. It checks the registry, proposes repairs with evidence, compares it with OpenStreetMap, generates addresses where there are none, and turns free text into coordinates and back.

## The hard problem

Four stages, each built on the one before:

1. **Data quality engine.** Detect and repair errors in the master data: dangling and disconnected segments, network gaps (such as the missing part of the Joá viaduct), house numbers out of order along a segment or on the wrong side by parity, address points outside their lot, overlapping lots, and wrong bairro attribution. Every repair is a proposal with a reason, a confidence and the evidence behind it, never a silent edit.
2. **Conflation with OpenStreetMap.** Match the city's segments to OSM ways (one-to-one, one-to-many and many-to-many) using geometry, direction, name and topology, then report what each side is missing: streets in OSM but not in the registry, and the reverse, with name and attribute disagreements. The OSM extract is supplied later by the user under the ODbL.
3. **Addresses for the informal city.** For AEIS areas (favelas and informal settlements), build the network of alleys and stairways, name it, choose a numbering direction for each path, and assign numbers with parity by side, so that every alley is covered and no formal addressing rule is broken.
4. **Geocoder and reverse geocoder.** Parse messy Brazilian addresses (abbreviations such as "R." and "Av.", typos, old street names, apartment and block suffixes, missing bairro), find the right segment, and interpolate the house number along it to the correct side. The reverse geocoder goes from a point to the nearest valid address.

Each stage depends on the earlier ones: conflation is only meaningful on a repaired network, generated favela addresses must follow the same rules the quality engine enforces, and the geocoder interpolates along the repaired and extended network.

## How it is checked

- **Planted errors in a clean copy.** A cleaned subset of the network gets errors planted at known places (cut segments, removed bridges, swapped numbers, flipped parity, moved points, overlapping lots, wrong bairros). Detection and repair are each scored by precision and recall per error type.
- **Conflation against known matches.** The network is perturbed (geometry noise, split and merged segments, deleted and added streets, renamed streets), so the true matches are known. Matching is scored by precision and recall of the match pairs, and the "missing on each side" report must list exactly the deleted and added streets.
- **Favela addressing.** A rule checker independent of the generator must find zero violations of the formal addressing rules (numbers increase along each path, even and odd on opposite sides, no duplicates on a path, every point on a named path), with 100% of alleys and stairways covered.
- **Geocoding accuracy.** 10% of real address points are held out. Messy text is generated for them with known abbreviations, typos, old names and suffixes, and the geocoder must place 95% of them within 20 m of the true point.
- **Speed.** 10,000 geocoding queries per second on the workspace desktop, measured by a benchmark in the repository.

## Data

From Data.Rio (the City of Rio de Janeiro's open data portal), exported on 27 November 2026 and supplied by the user as CSV files:

- street segments (`logradouro`) with address ranges per side, hierarchy, direction and segment type;
- address points (`numero_porta`), lots (`lote`), bairros (`bairro`) and AEIS areas (`aeis`);
- the city boundary (`rio_janeiro`).

An OpenStreetMap extract of the city is supplied later by the user, under the ODbL. Synthetic: the planted errors, the perturbed networks and the messy address text. Details are in [docs/data.md](docs/data.md).

## Rules this project follows

- Data files stay out of git until their license is recorded. OSM data and anything derived from it stays under the ODbL and is attributed.
- No personal data. Address points are places, not people.
- No machine learning. Parsing, matching and repair are rule-based, geometric and statistical, so every result can be explained.
- The workspace desktop has no internet; everything runs on local files.

## Status

Starting point only. The plan is in [ROADMAP.md](ROADMAP.md), and the research behind it in [docs/research.md](docs/research.md).

## Built with

- Python 3.12 and NumPy for geometry, the quality engine, conflation, address generation and the geocoder
- FastAPI and uvicorn for the geocoding service and a review map
- pytest

## Setup

```bash
python3.12 -m venv .venv
source .venv/bin/activate
pip install -e ".[dev]"
pytest
```

## License

MIT, see [LICENSE](LICENSE). Uses public data from the City of Rio de Janeiro via Data.Rio. Not affiliated with the City of Rio de Janeiro or with OpenStreetMap.
