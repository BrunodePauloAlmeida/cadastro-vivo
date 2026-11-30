# Roadmap

## Where this is going

Cadastro Vivo becomes a working address authority for Rio built on the City's own master data: a registry checked and repaired with evidence, a clear list of where it and OpenStreetMap disagree, addresses for every alley and stairway in the favelas, and a fast geocoder that understands how people really write addresses. This will take many sessions; one session should move one or two phases forward.

## Constraints

- No internet on the workspace desktop. The Data.Rio CSV files and the OpenStreetMap extract are supplied by the user and stay out of git.
- Synthetic data where real data does not exist: planted errors, perturbed networks and messy address text are generated with fixed seeds.
- No machine learning. Everything is rule-based, geometric or statistical, and explainable.
- Back end in Python with NumPy; the review map runs in the desktop's Chrome.

## Phases

### 1. Loading and geometry core
- [ ] Load segments, address points, lots, bairros and AEIS from CSV into compact NumPy arrays
- [ ] Projected coordinates (metres), segment graph with nodes and degrees, spatial grid index
- [ ] Point-on-segment projection with side of street and distance along

### 2. Data quality: detection
- [ ] Dangling ends, disconnected components and near-miss junctions, with viaduct, bridge and tunnel exceptions
- [ ] Gaps in through routes (such as the Joá viaduct)
- [ ] House numbers out of order along a street and on the wrong side by parity
- [ ] Address points outside their lot, overlapping lots, wrong bairro attribution
- [ ] Planted-error generator on a clean subset; precision and recall per error type

### 3. Data quality: repair
- [ ] Repair proposals with reason, confidence and evidence (snap, bridge a gap, renumber, flip side, move point, reassign bairro)
- [ ] Repairs that do not create new errors (re-run every check after each batch)
- [ ] Repair precision and recall on planted errors; a review map of proposals

### 4. Conflation with OpenStreetMap
- [ ] Read a user-supplied OSM extract (ways, names, highway classes)
- [ ] Staged, scored matching: geometry, direction, name, topology; one-to-many and many-to-many
- [ ] Perturbed-network generator with known matches; precision and recall per road pattern
- [ ] Missing-on-each-side and attribute-disagreement reports

### 5. Addresses for the informal city
- [ ] Alley and stairway network inside each AEIS (segments with `sentido_unico = N`, plus OSM paths if allowed)
- [ ] Path naming, numbering direction from the entry point on a formal street, parity by side
- [ ] Independent rule checker; zero violations and 100% coverage of alleys and stairways

### 6. Geocoder
- [ ] Address parser: street types and abbreviations, typos, old names, apartment, block and lot suffixes
- [ ] Name index with fuzzy matching; candidate segments ranked by name, number range, bairro and CEP
- [ ] House-number interpolation along the segment, on the correct side
- [ ] Reverse geocoder; held-out evaluation with synthetic messy text

### 7. Speed and service
- [ ] Batch and service geocoding (FastAPI); benchmark of queries per second
- [ ] Profiling and compact indexes until the target is met

## Done means

- Detection of planted errors reaches at least 0.95 precision and 0.95 recall for every error type, and repair at least 0.90 for both.
- Conflation on perturbed networks reaches at least 0.95 precision and 0.90 recall of match pairs, and the missing-street reports list every deleted and added street.
- Generated favela addresses have zero rule violations and cover 100% of alleys and stairways in every AEIS.
- On 10% held-out address points with synthetic messy text, 95% are geocoded within 20 m of the true point.
- The geocoder answers 10,000 queries per second on the workspace desktop.
- A full run of all checks on the 132,000 segments and 785,825 points finishes in under 10 minutes.

## Open decisions

- Which numbering rule to assume for generated addresses (metric distance or sequential), given that Rio does not clearly follow the metric rule.
- How to name alleys and stairways that have no official name, and whether names should come from OSM.
- Whether ODbL-derived conflation output can ever be shared, and in what form.
- How to treat old street names: a supplied list, or names found only in OSM.

## Later

- An edit history so that each accepted repair can be undone
- Export of repairs in a format the City's data team could review
