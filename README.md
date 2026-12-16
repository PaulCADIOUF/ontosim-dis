# OntoSim-Dis

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25218218.svg)](https://doi.org/10.5281/zenodo.25218218)

*An OWL 2 ontology of disease simulation models.*

Documentation: <https://w3id.org/ontosim-dis>

OntoSim-Dis is an OWL 2 DL ontology of disease simulation models. It describes a model, compartmental or agent-based: its structure, its parameters, its execution. It also describes what the model represents: the disease, that is, its health states, the transitions between these states and what governs each transition, and the context for which the model was built. It focuses on infectious diseases: a dedicated module covers pathogens, hosts, vectors, reservoirs and transmission routes, on top of a core common to all diseases.

Its central distinction concerns risk: does it depend on the state of the population, as in a communicable disease, or only on the individual? You describe a model and the disease it represents, and the reasoner infers whether the disease is coupled to the population, and whether the model captures this coupling.

This repository accompanies the doctoral thesis of **Paul Cheikh Anta Diouf**,
Université Assane Seck de Ziguinchor, LI3 laboratory.

## Contents

| Folder | Contents |
|---|---|
| `src/ontology/` | the 10 modules of the ontology and the umbrella file that brings them together, in Turtle |
| `src/applications/` | the applications, outside the ontology:: one file per case study, described with the vocabulary of the ontology |
| `tests/` | test cases to open with the ontology, and in `tests/requetes/` the SPARQL queries for the competency questions |
| `tools/` | the verification scripts |
| `docs/` | the design documents |

## The modules

| File | Contents | Imports |
|---|---|---|
| `layer1_foundational.ttl` | terms reused from BFO, RO and IAO | — |
| `layer2_modsim.ttl` | modeling and simulation, common to all types of models | layer 1 |
| `layer3a_mas.ttl` | agent-based models | layer 2 |
| `layer3b_equations.ttl` | compartmental models | layer 2 |
| `layer4-ogms.ttl` | terms reused from OGMS | layer 1 |
| `layer4_core.ttl` | the disease: health states, transitions, determinants | layer 2, OGMS |
| `layer4_infectious.ttl` | infectious diseases: pathogen, transmission route, reservoir | 4-Core |
| `layer4-context.ttl` | context: population, region, climate, health infrastructure | layer 2 |
| `layer4-checks.ttl` | checks between the disease and the models: static approximations | 3A, 3B, 4-Core |
| `layer4-transfer.ttl` | change of context: parameters to re-estimate, to replace or to recalculate | 4-Context |
| `ontosim-dis.ttl` | the complete ontology: no terms of its own, only the metadata of the whole | the 10 modules |

## Opening the ontology

Open a module in [Protégé](https://protege.stanford.edu/) (version 5.6 or later), directly from `src/ontology/`: Protégé finds the modules it imports in that same folder, thanks to the `catalog-v001.xml` file. To get the whole ontology at once, open `ontosim-dis.ttl`.

Recommended reasoner: HermiT.

## License

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/): free reuse, provided the author is credited.

<br>

<p align="center">
  🦋<br>
  <i>Made with love and for love.</i>
</p>