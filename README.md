# Computational Research for Coastal Water Quality and Waterborne Illness

This repository archives computational research conducted during my doctoral studies in Computer Science at the University of Illinois Chicago (UIC). The research focuses on coastal and recreational water quality, recreational and occupational waterborne illness, environmental data integration, and machine learning for fecal indicator bacteria (FIB) prediction across geographically diverse monitoring locations.

The collection comprises **42 Jupyter notebooks**, **7,449 code cells**, **approximately 102,000 lines of code-cell source**, and ontology development artifacts, documenting several years of exploratory computational research.

Code counts include duplicated and adapted code, comments, and abandoned experiments; they measure recorded research activity rather than unique implementation effort.

## Research areas

The work encompasses three complementary research areas:

| Research area | Primary focus |
|---|---|
| Ontology and knowledge engineering | Formal domain modeling, semantic representation, ontology reuse, and knowledge graph construction |
| Environmental data engineering | Data acquisition, integration, geospatial processing, and spatial and temporal feature construction |
| Machine learning and transfer learning | Predictive modeling, domain adaptation, graph learning, and experimental evaluation |

### Ontology and knowledge engineering

- Collaborative domain ontology development with scientists studying recreational and occupational waterborne illness.
- Automated UMLS concept retrieval and expert-guided terminology selection.
- OWL ontology development using Protégé and WebProtégé.
- Experimental ontology extraction and axiom reuse using ROBOT.
- RDF-based knowledge graph construction and semantic data integration.
- SPARQL and GeoSPARQL querying, entity linking, and knowledge graph embeddings.

### Environmental data engineering

- Acquisition and integration of heterogeneous scientific and environmental datasets.
- Spatial and temporal alignment of environmental observations and water-quality measurements.
- Geospatial analysis, monitoring-location matching, and feature engineering.
- Environmental time-series processing and exploratory data analysis.
- Dataset preparation for predictive modeling and cross-location transfer learning.

### Machine learning and transfer learning

- Supervised machine learning and statistical modeling.
- Single-source and multi-source transfer learning.
- Supervised, unsupervised, and semi-supervised domain adaptation.
- Deep learning, recurrent networks, and transformer architectures.
- Graph neural networks and spatiotemporal forecasting.
- Experimental evaluation across geographic locations and varying amounts of labeled target-domain data.

The computational experiments utilize PyTorch, TensorFlow, Keras, scikit-learn, PyTorch Geometric, DGL, StellarGraph, Apache Jena, RDFLib, and numerous scientific computing and geospatial libraries.

## Research context

The early stages of the project emphasized ontology engineering, collaborative domain conceptualization, and semantic integration of environmental data. The project subsequently shifted its primary emphasis toward machine learning, predictive modeling, and transfer learning across monitoring locations.

Additional exploratory ontology, knowledge graph, and graph-learning investigations continued alongside the project's primary research direction.

The collection captures both collaborative project-related research and independent methodological investigations. The notebooks and ontology artifacts are preserved as historical research records rather than a unified software package or fully reproducible experimental pipeline.

## Repository guide

| Resource | Description |
|---|---|
| [INDEX.md](INDEX.md) | Notebook descriptions, quantitative statistics, and library inventory |
| [METHODS.md](METHODS.md) | Research questions, methodologies, ontology development, computational approaches, and experimental methods |
| [THIRD_PARTY.md](THIRD_PARTY.md) | Upstream research implementations, references, and attribution inventory |
| [notebooks/](notebooks/) | Computational research and experimental notebooks |
| [ontologies/](ontologies/) | Domain ontology and experimental ontology reuse artifacts |

## Start here

### Ontology engineering and semantic integration

- [ROWIO ontology artifacts](ontologies/)
- [Ontology processing and exploration](notebooks/ONR%20ontology.ipynb)
- [Facility Registry Service and Apache Jena](notebooks/ONR%20-%20Jena-FRS-NationalSingle.ipynb)
- [Semantic and geospatial querying](notebooks/ONR%20-%20JenaGeoSPARQL.ipynb)
- [Knowledge graph generation](notebooks/ONR%20-%20kgen.ipynb)

### Environmental data engineering

- [Environmental dataset acquisition and integration](notebooks/ONR%20-%20datasets.ipynb)
- [BEACON data exploration and feature construction](notebooks/ONR%20-%20BEACON.ipynb)
- [Spatial exploratory data analysis](notebooks/SEDA.ipynb)

### Machine learning and transfer learning

- [BEACON FIB prediction and decision thresholds](notebooks/ONR%20-%20BEACON%20FIB%20%2B%20DT.ipynb)
- [Transfer learning results](notebooks/ONR%20-%20results.ipynb)
- [Searcy 2020 replication and extensions](notebooks/searcy-2020.ipynb)
- [ES&T experiment code generator](notebooks/ES%26T_%20test%20code%20generator.ipynb)
- [Semi-supervised domain adaptation](notebooks/SSDA.ipynb)

## Related publications

The experiments share scientific motivations, datasets, and methodological approaches with publications arising from the broader research project. This collection documents additional exploratory research and is not intended as the official reproducibility repository for those publications.

## Running notebooks

Use Jupyter with Python 3 and install the libraries imported by the notebook you plan to run. There is no single environment specification because the experiments were developed over multiple years and use different packages.

Some notebooks expect local datasets, generated intermediate files, external research implementations, or software environments that are not included here. See individual notebook data-loading and setup cells for relevant filenames, sources, and dependencies.

External APIs may require credentials. Supply credentials through environment variables or a local secret manager, never by saving them in notebook cells or outputs.

Results and code may require adaptation before they can be rerun.

## Data, ownership, and reuse

Referenced environmental datasets are not bundled with this repository. Data sources are cited or linked in individual notebooks where available; each source's access terms and license apply independently.

Some notebooks include adapted research implementations, tutorial examples, or references to third-party projects. The ontology artifacts also incorporate concepts, terminology, classes, and axioms from existing biomedical and environmental vocabularies. These materials remain subject to their respective upstream terms.

See [THIRD_PARTY.md](THIRD_PARTY.md) for a preliminary inventory of upstream research implementations and attribution requirements.

The ownership and reuse terms for this collection have not yet been established. **No new license is granted at this time.** Existing third-party licenses remain applicable to their respective materials. Publication rights, collaborator contributions, and upstream redistribution permissions must be resolved before public release.

For questions about the research, contact the repository maintainer.

## Research contributions and acknowledgments

The notebook collection primarily documents computational research and experimental implementations developed by David Shumway during doctoral studies at UIC, including original code, adapted research implementations, and exploratory methodological investigations.

The work was conducted within and alongside a collaborative, interdisciplinary research project involving computer scientists and environmental health researchers.

The development of ROWIO benefited particularly from collaboration with the project's epidemiology team, whose contributions included scientific domain conceptualization, identification of relevant terminology, and iterative review and selection of candidate ontology concepts.

Related publications reflect the contributions of the broader research team.

## Funding acknowledgment

This work was conducted as part of research sponsored by the Department of the Navy, Office of Naval Research (ONR), under award number N00014-21-1-2286.

Any opinions, findings, conclusions, or recommendations expressed in this material are those of the author and do not necessarily reflect the views of the Office of Naval Research.
