# Research methods and computational approaches

This document summarizes the research methodologies, computational approaches, and experimental implementations developed and investigated during the project. The research spans three complementary areas:

| Research area | Primary focus |
|---|---|
| Ontology and knowledge engineering | Formal domain modeling, semantic representation, knowledge graph construction, and ontology reuse |
| Environmental data engineering | Data acquisition, integration, geospatial processing, and spatial and temporal feature construction |
| Machine learning and transfer learning | Predictive modeling, domain adaptation, graph learning, and experimental evaluation |

The collection of 42 Jupyter notebooks documents a substantial portion of this research, although some activities, particularly collaborative ontology development in Protégé and WebProtégé, occurred outside the notebooks.

For computational experiments, this inventory distinguishes **functional evidence** (a model, algorithm, or custom class is defined, constructed, trained, evaluated, or used to produce results) from imports and references alone. The notebooks are exploratory research records: they include original and adapted code, repeated experiments, commented branches, preliminary investigations, and discontinued approaches. A constructor or training call in source does not establish that the cell ran successfully in the current saved notebook state.

This document is a methodological and source-level map for research review, not a claim that every listed approach produced a validated or published result. See [INDEX.md](INDEX.md) for notebook-level scope and statistics and [THIRD_PARTY.md](THIRD_PARTY.md) for upstream code and attribution review.

## Research questions

The research investigates several challenges associated with representing, integrating, and modeling scientific knowledge and data in the domain of coastal water quality and recreational and occupational waterborne illness.

### Knowledge representation and semantic integration

- How can the domain of recreational and occupational waterborne illness be formally represented in collaboration with domain scientists?
- How can existing biomedical and environmental ontologies and controlled vocabularies be reused to construct a domain-specific ontology?
- How can automated concept retrieval be combined with expert-guided terminology selection and curation?
- Can existing ontology relationships and logical axioms be incorporated into a newly developed domain ontology through automated ontology extraction and reuse?
- How can heterogeneous environmental, geographic, and water-quality datasets be represented and integrated using knowledge graphs?
- How can semantic and geospatial queries support exploration of relationships across scientific data sources?
- Can knowledge graph embeddings and graph-learning methods provide useful computational representations of semantically structured data?

### Environmental data engineering

- How can heterogeneous environmental observations be integrated across data sources, monitoring locations, spatial resolutions, and temporal frequencies?
- How can geographically distributed environmental measurements be associated with water-quality observations?
- How do spatial and temporal feature representations, environmental predictors, and sampling strategies influence predictive performance?
- How can historical observations and environmental time series be represented for downstream computational analysis?

### Machine learning and transfer learning

- How well do predictive models generalize to previously unseen monitoring locations?
- Can transfer learning improve prediction when labeled target-domain observations are limited?
- How does the availability of target-domain training data affect predictive performance?
- Which source locations, or combinations of source locations, provide useful training data for a given target location?
- How do supervised and unsupervised domain adaptation methods compare with conventional learning baselines?
- Can spatial relationships, temporal dependencies, and graph-based representations improve predictive performance?
- How do model architectures, training strategies, and hyperparameter configurations influence predictive performance?

## Ontology engineering, knowledge representation, and semantic integration

Ontology engineering and knowledge graph research constituted a major component of the early stages of the project, beginning in the first year of the research grant. Subsequent investigations continued alongside machine learning research, including exploratory work outside the project's primary research direction.

### ROWIO domain ontology

The Recreational and Occupational Waterborne Illness Ontology (ROWIO) was developed in collaboration with the project's domain scientists. Waterborne illness, associated exposure pathways, and their relationship to environmental conditions provided a central scientific motivation for the broader research project.

Ontology development combined collaborative domain conceptualization, automated terminology retrieval, expert-guided concept selection, class hierarchy construction, and reuse of existing biomedical and environmental ontologies.

The development process included:

1. **Domain conceptualization:** Domain scientists identified concepts relevant to recreational and occupational waterborne illness.
2. **Automated terminology expansion:** An initial set of Unified Medical Language System (UMLS) concepts identified by the domain scientists was expanded through automated retrieval of related concepts, producing a candidate collection of several hundred concepts.
3. **Expert-guided concept selection:** Domain scientists reviewed and narrowed the candidate collection to concepts relevant to the intended scientific domain.
4. **Ontology construction:** Selected concepts were organized using UMLS Semantic Types and classes from existing biomedical and environmental ontologies. Collaborative ontology development was conducted using Protégé and WebProtégé.
5. **Experimental ontology reuse:** The ROBOT ontology tool was used to investigate the extraction and incorporation of existing ontology relationships, logical axioms, and supporting classes.

The represented domain encompasses recreational and occupational aquatic activities, aquatic environments, environmental conditions, pathogens, exposure pathways, waterborne diseases, and associated clinical symptoms.

### Ontology development artifacts

Two ontology artifacts represent different aspects of the development process:

| Ontology artifact | Named classes | UMLS concept classes | Object properties | OWL restrictions |
|---|---:|---:|---:|---:|
| `ROWIO.ttl` | 184 | 141 | 31 | 0 |
| `ROWIO-test.owl` | 935 | 528 | 56 | 174 |

**ROWIO.ttl — Curated domain ontology**

The first artifact primarily represents a curated class hierarchy, reused ontology classes, and associated semantic annotations. It contains 184 named classes, including 141 UMLS concept classes and 21 UMLS Semantic Type classes.

Object properties were declared to support more expressive domain modeling, although their use in formal relationships and class restrictions remained largely undeveloped.

**ROWIO-test.owl — Experimental ontology reuse and axiom extraction**

The second artifact represents an experimental investigation into automated ontology reuse using ROBOT. It contains 935 named classes, 56 object properties, 174 OWL restrictions, and additional equivalent-class, subclass, and property axioms.

The experimental artifact incorporates content from multiple biomedical and environmental ontologies and vocabularies, including:

- Unified Medical Language System (UMLS) and UMLS Semantic Types
- Basic Formal Ontology (BFO)
- Exposure Ontology (ExO)
- Infectious Disease Ontology (IDO)
- Gene Ontology (GO)
- Pathogen Transmission Ontology (TRANS)
- Information Artifact Ontology (IAO)
- CRISP Thesaurus (CSP)

The objective was to investigate whether existing logical structures and semantic relationships could be reused rather than manually reconstructing all relationships within the new domain ontology.

The class counts describe the contents of the surviving ontology artifacts, including reused and supporting classes; they do not represent counts of independently authored or individually curated concepts.

The experimental ontology reuse workflow included an intermediate aggregation of existing biomedical and environmental ontologies. The surviving merged artifact contains 986 named classes and 364 OWL restrictions from multiple source ontologies. A separate extraction artifact contains 935 named classes, including 528 UMLS concept classes, together with 174 OWL restrictions.

Comparison of these artifacts indicates a workflow involving source ontology aggregation, selective ontology extraction, and integration with biomedical terminology.

The project subsequently shifted its primary research emphasis toward machine learning and transfer learning. Consequently, the experimental ontology was not developed into a finalized, formally validated domain ontology.

### Knowledge graph construction and semantic data integration

Beginning in the first year of the project, ontology and knowledge graph investigations also took place within computational notebooks. These experiments explored the representation and integration of heterogeneous environmental, geographic, facility registry, and water-quality data using semantic web and knowledge graph technologies.

Research activities included:

- RDF-based knowledge representation and graph construction.
- Programmatic OWL ontology processing and exploration.
- Ontology resource extraction and reuse.
- Knowledge graph generation and data transformation.
- Semantic integration of environmental monitoring and facility registry data.
- Entity linking and semantic enrichment.
- SPARQL and GeoSPARQL querying.
- Geospatial knowledge representation and analysis.
- Exploration of graph-based representations of scientific data.

Early investigations included experiments with the Facility Registry Service (FRS), Apache Jena, and GeoSPARQL. These explored semantic and geospatial approaches to integrating and querying environmental information.

Representative notebooks include:

- [ONR ontology](notebooks/ONR%20ontology.ipynb)
- [ontology EDA](notebooks/ontology%20EDA.ipynb)
- [ONR - Jena-FRS-NationalSingle](notebooks/ONR%20-%20Jena-FRS-NationalSingle.ipynb)
- [ONR - JenaGeoSPARQL](notebooks/ONR%20-%20JenaGeoSPARQL.ipynb)
- [ONR - kgen](notebooks/ONR%20-%20kgen.ipynb)
- [kglab onr](notebooks/kglab%20onr.ipynb)
- [ONR - scispacy](notebooks/ONR%20-%20scispacy.ipynb)
- [ONR - example BEACON (14-19)](notebooks/ONR%20-%20example%20BEACON%20%2814-19%29.ipynb)
- [ONR - wq-STORET14](notebooks/ONR%20-%20wq-STORET14.ipynb)

The notebook collection captures portions of this work but does not represent the entirety of the collaborative ontology development conducted in Protégé and WebProtégé.

### Notebook connections to the ontology artifacts

Two notebooks provide a traceable connection between the saved ontology artifacts and subsequent computational experiments:

- [ONR ontology](notebooks/ONR%20ontology.ipynb) documents UMLS concept and relation processing, RDF/OWL exploration, and a ROBOT workflow that merges source ontologies with ROWIO-derived content and runs a STAR extraction. Its intermediate filenames include `merged2.owl` and `extracted3.owl`; the extraction command assigns the ontology IRI `https://semanticweb.org/ROWIO-test.owl`, which matches the IRI in the saved `ROWIO-test.owl` artifact. This supports a strong lineage connection, although the notebook does not prove the committed file is byte-identical to that historical intermediate.
- [searcy-2020](notebooks/searcy-2020.ipynb) contains code and experiment notes for loading ROWIO/ENVO ontology variants into graphs and deriving ontology-based features. Several notes explicitly refer to `extracted3.owl` combined with ENVO content. This suggests the extracted ontology informed later feature experiments, but the notebook references local files and does not establish that the committed `ROWIO-test.owl` file was used directly.

Other notebooks show related ontology tooling or semantic-data work, including [ONR - data prep](notebooks/ONR%20-%20data%20prep.ipynb) (an `ONR-Diving.owl` loading example), [ONR - Jena-FRS-NationalSingle](notebooks/ONR%20-%20Jena-FRS-NationalSingle.ipynb), [ONR - JenaGeoSPARQL](notebooks/ONR%20-%20JenaGeoSPARQL.ipynb), [ONR - kgen](notebooks/ONR%20-%20kgen.ipynb), and [kglab onr](notebooks/kglab%20onr.ipynb). These concern ontology tooling, RDF, or knowledge graph methods; the available notebook evidence does not directly tie them to either saved ROWIO artifact.

### Knowledge graph learning

Complementary investigations explored machine learning over graph-structured and semantically represented data. These included knowledge graph embeddings, relational graph convolutional networks, heterogeneous graph learning, temporal knowledge graphs, knowledge graph completion, and rule-learning tools.

Embedding and graph-learning experiments investigated architectures and methods including DistMult, ComplEx, GCN, R-GCN, GraphSAGE, HinSAGE, and temporal knowledge graph models.

These investigations represent an intersection between knowledge representation and machine learning, although not all experiments were directly integrated with ROWIO or with the subsequent water-quality prediction pipelines.

The graph-learning experiments are described further in the graph neural networks and knowledge graph embeddings section below.

## Environmental data engineering and feature representation

Environmental data acquisition, integration, and preprocessing constituted a substantial component of the computational research and supported both semantic integration and predictive modeling investigations.

The research involved heterogeneous observations from geographically distributed environmental monitoring locations and scientific data services, including water-quality measurements, meteorological observations, oceanographic measurements, and geographic information.

Data sources investigated included Water Quality Portal/WaterQualityData.us, BEACON, NOAA, the National Data Buoy Center (NDBC), the National Renewable Energy Laboratory (NREL), and the EPA Facility Registry Service (FRS), among others.

Research activities included:

- Automated acquisition of scientific data from external services and downloadable datasets.
- Integration and harmonization of heterogeneous environmental data sources.
- Spatial and temporal association of environmental observations with water-quality measurements.
- Geographic coordinate processing, spatial proximity analysis, and monitoring-location matching.
- Temporal alignment, resampling, and aggregation of observations.
- Missing-value handling, duplicate removal, normalization, and standardization.
- Construction of historical, lagged, and rolling-window features.
- Exploratory spatial and temporal data analysis.
- Preparation of datasets for regression, classification, time-series modeling, transfer learning, and graph-based experiments.

Feature representations investigated include historical fecal indicator bacteria (FIB) measurements, meteorological variables, water temperature, precipitation, salinity, tides, currents, solar radiation, geographic coordinates, and temporal attributes.

The exact combination of predictors, preprocessing operations, and spatial and temporal resolutions varies across experimental datasets.

Representative notebooks include:

- [ONR - datasets](notebooks/ONR%20-%20datasets.ipynb)
- [ONR - BEACON](notebooks/ONR%20-%20BEACON.ipynb)
- [ONR - data prep](notebooks/ONR%20-%20data%20prep.ipynb)
- [ONR - wq-STORET14](notebooks/ONR%20-%20wq-STORET14.ipynb)
- [ONR - National FRS EDA](notebooks/ONR%20-%20National%20FRS%20EDA.ipynb)
- [ONR - map](notebooks/ONR%20-%20map.ipynb)
- [SEDA](notebooks/SEDA.ipynb)
- [searcy-2020](notebooks/searcy-2020.ipynb)
- [exp2](notebooks/exp2.ipynb)
- [exp3](notebooks/exp3.ipynb)

## Frameworks, tools, and usage patterns

### Ontology engineering and semantic technologies

- **Protégé and WebProtégé:** Collaborative ontology development, domain conceptualization, OWL class hierarchy construction, terminology organization, and ontology exploration.
- **UMLS and UMLS Semantic Types:** Biomedical terminology retrieval, automated concept expansion, expert-guided concept selection, and semantic categorization.
- **ROBOT:** Experimental ontology extraction and reuse, including the incorporation of existing classes, relationships, and logical axioms.
- **OWL and RDF:** Formal knowledge representation, ontology processing, semantic data modeling, and knowledge graph construction.
- **Apache Jena, SPARQL, and GeoSPARQL:** Semantic and geospatial data representation, graph querying, and experiments involving environmental monitoring and facility registry data.
- **RDFLib and kglab:** Programmatic RDF processing, knowledge graph construction, and semantic data exploration within Python notebooks.
- **scispaCy:** Biomedical entity-linking and semantic enrichment experiments.
- **KGen and AMIE:** Knowledge graph generation and rule-learning investigations, including experimental tool integrations and references.

### Scientific computing and environmental data engineering

- **NumPy, pandas, and SciPy:** Numerical computing, scientific data manipulation, statistical processing, matrix operations, and environmental dataset preparation.
- **Geospatial and spatial-analysis libraries:** GeoPandas, Shapely, GeoPy, OSMnx, PyProj, Rasterio, and PySAL components appear across geographic data processing and spatial analysis investigations.
- **Matplotlib, Seaborn, and Plotly:** Exploratory data visualization, spatial and temporal analysis, experimental performance comparisons, and scientific result presentation.

### Machine learning and deep learning

- **scikit-learn:** Used functionally for conventional regression and classification baselines, preprocessing, cross-validation, and search. Examples include random forests, decision trees, linear/logistic regression, ridge/lasso, support-vector methods, and K-nearest neighbors. Prominent notebooks include [ONR - BEACON](notebooks/ONR%20-%20BEACON.ipynb), [ONR - BEACON FIB + DT](notebooks/ONR%20-%20BEACON%20FIB%20%2B%20DT.ipynb), [searcy-2020](notebooks/searcy-2020.ipynb), [ES&T_ test code generator](notebooks/ES%26T_%20test%20code%20generator.ipynb), and [ONR_ Chicago](notebooks/ONR_%20Chicago.ipynb).
- **TensorFlow/Keras:** Used for neural-network and time-series experiments, including dense networks and recurrent/convolutional layers. Functional examples appear in [ONR - BEACON](notebooks/ONR%20-%20BEACON.ipynb), [ONR - datasets](notebooks/ONR%20-%20datasets.ipynb), [searcy-2020](notebooks/searcy-2020.ipynb), and [SEDA](notebooks/SEDA.ipynb). Some notebooks also import Keras while exploring other frameworks; an import alone is not counted as functional use.
- **PyTorch/PyG:** Used for custom neural and graph-learning experiments, including custom model definitions, tensor operations, data loaders, optimization, training loops, spatial graph construction, and spatiotemporal modeling. Examples appear in [SSDA](notebooks/SSDA.ipynb), [exp2](notebooks/exp2.ipynb), [searcy-2020](notebooks/searcy-2020.ipynb), and graph-learning notebooks. PyTorch-related imports elsewhere can be exploratory or setup-only.
- **ADAPT and other domain adaptation implementations:** Supervised, unsupervised, and semi-supervised domain adaptation experiments, including library-provided methods, adapted implementations, and custom implementations.

### Graph learning and knowledge graph embeddings

- **StellarGraph:** Graph convolutional networks, relational graph learning, heterogeneous graph representations, and graph embedding experiments.
- **DGL:** Graph construction, graph neural network investigations, and adapted graph-learning tutorials.
- **PyTorch Geometric and PyTorch Geometric Temporal:** Spatial and temporal graph construction, graph neural networks, recurrent graph models, and graph-based prediction experiments.
- **PyKEEN:** Knowledge graph embedding framework investigations.
- **NetworkX and node2vec:** Graph representation, analysis, and graph embedding investigations.

Graph-learning experiments span both semantically structured knowledge graphs and graphs constructed from environmental observations and spatial relationships.

The presence of a framework or tool in the research collection does not necessarily establish a completed or validated implementation. See [INDEX.md](INDEX.md) for import statistics and [THIRD_PARTY.md](THIRD_PARTY.md) for referenced upstream implementations and research software.

## Machine learning tasks and model families

### Regression and classification

The collection includes both continuous FIB concentration prediction and classification against beach-action or other thresholds. Some notebooks perform regression and then score whether a prediction crosses a threshold; others train classifiers directly.

Functional baseline families include:

- **Tree ensembles and single trees:** Random forest and decision tree regressors/classifiers; gradient-boosted implementations such as XGBoost, CatBoost, and LightGBM also appear in model experiments.
- **Linear and kernel models:** Linear/logistic regression, ridge, lasso, support-vector regression/classification, and K-nearest neighbors.
- **Neural baselines:** Multilayer perceptrons and related dense networks.

Representative notebooks include [ONR - BEACON FIB + DT](notebooks/ONR%20-%20BEACON%20FIB%20%2B%20DT.ipynb), [ONR - BEACON](notebooks/ONR%20-%20BEACON.ipynb), [searcy-2020](notebooks/searcy-2020.ipynb), [Lucius_Guo](notebooks/Lucius_Guo.ipynb), [ONR - results](notebooks/ONR%20-%20results.ipynb), and [ES&T_ test code generator](notebooks/ES%26T_%20test%20code%20generator.ipynb).

### Recurrent, convolutional, and transformer models

Time-series experiments include LSTM and GRU recurrent models, bidirectional recurrent variants, temporal convolution/Conv1D models, and transformer encoders. The source contains custom neural model classes as well as library-provided layers. Examples are concentrated in [ONR - BEACON](notebooks/ONR%20-%20BEACON.ipynb), [ONR - datasets](notebooks/ONR%20-%20datasets.ipynb), [exp2](notebooks/exp2.ipynb), [exp3](notebooks/exp3.ipynb), [searcy-2020](notebooks/searcy-2020.ipynb), and [ONR - timeseries tgcn](notebooks/ONR%20-%20timeseries%20tgcn.ipynb).

These are experimental branches with varying data windows, temporal resolutions, and train/test splits; they should not be treated as one standardized benchmark.

### Graph neural networks and knowledge graph embeddings

Graph-oriented work includes graph convolutional networks (GCN), relational GCN (R-GCN), GraphSAGE/HinSAGE-style models, graph temporal convolution, and experiments referencing Graph WaveNet and other graph architectures. Knowledge-graph work includes embedding/model families such as DistMult and ComplEx, plus linked-data and graph-query pipelines. Relevant notebooks include [ONR - ML1](notebooks/ONR%20-%20ML1.ipynb), [ONR - sg-gcn](notebooks/ONR%20-%20sg-gcn.ipynb), [ONR - sg-gcn-nc](notebooks/ONR%20-%20sg-gcn-nc.ipynb), [ONR - sg-rgcn](notebooks/ONR%20-%20sg-rgcn.ipynb), [ONR - sg-hinsage](notebooks/ONR%20-%20sg-hinsage.ipynb), [ONR - sg-distmult _ dgl _ AMIE TSVs](notebooks/ONR%20-%20sg-distmult%20_%20dgl%20_%20AMIE%20TSVs.ipynb), [ONR - sg-complex](notebooks/ONR%20-%20sg-complex.ipynb), and [ONR - timeseries tgcn](notebooks/ONR%20-%20timeseries%20tgcn.ipynb).

Some graph notebooks are short setup or prototype records; their inclusion indicates an experiment or model path in the source, not a validated comparative result.

Graph-learning investigations encompass two complementary directions: learning over semantically represented knowledge graphs, including relational and heterogeneous graph structures, and learning over graphs constructed from environmental observations, geographic relationships, and temporal dependencies. The former investigates computational representations of entities and semantic relationships, while the latter primarily investigates spatial and spatiotemporal predictive modeling.

## Transfer learning and domain adaptation

The experiments compare source-only, target-only, and cross-location training, with varying amounts of target labels and combinations of source locations. The central methods are organized by whether target labels are used during adaptation.

### Supervised domain adaptation

These methods use labeled target-domain examples during adaptation or training:

1. **EasyAdapt (Feature Augmentation):** represents source and target examples in a shared augmented feature space with domain-specific feature blocks, enabling a supervised learner to use both domains while distinguishing their contributions. The method is from Hal Daumé III, “Frustratingly Easy Domain Adaptation” (2009; [paper](https://aclanthology.org/P09-1032/)). It is used in source/target experiments with target training fractions.
2. **Balanced Weighting:** reweights source and target examples to balance their influence on the supervised objective. The [ADAPT `BalancedWeighting` documentation](https://adapt-python.github.io/adapt/generated/adapt.instance_based.BalancedWeighting.html) cites Wu and Dietterich, “Improving SVM Accuracy by Training on Auxiliary Data Sources,” ICML 2004 ([paper record and DOI](https://doi.org/10.1145/1015330.1015436)).

### Unsupervised domain adaptation

These methods adapt using unlabeled target-domain features:

1. **CORAL (Correlation Alignment):** aligns source and target feature covariance. The foundational method is described by Sun, Feng, and Saenko, “Correlation Alignment for Unsupervised Domain Adaptation” ([arXiv:1612.01939](https://arxiv.org/abs/1612.01939)). Neural-network experiments may use **Deep CORAL**, the nonlinear extension by Sun and Saenko ([arXiv:1607.01719](https://arxiv.org/abs/1607.01719); ECCV 2016).
2. **Subspace Alignment (SA):** learns a mapping between source and target subspaces. Fernando et al., “Unsupervised Visual Domain Adaptation Using Subspace Alignment,” ICCV 2013 ([CVF Open Access paper](https://openaccess.thecvf.com/content_iccv_2013/html/Fernando_Unsupervised_Visual_Domain_2013_ICCV_paper.html)).

These four methods are the primary DA approaches to highlight in this research collection. Related experiments also include MMD/distribution-distance approaches, adversarial adaptation (DANN/ADDA-style), SASA, AdaTime, DeCoTa, C-Mixup, mixup, and semi-supervised methods. These secondary method names may refer to code integrations, exploratory comparisons, or references, rather than a consistent implementation across notebooks.

The main records are [searcy-2020](notebooks/searcy-2020.ipynb), [ONR - results](notebooks/ONR%20-%20results.ipynb), [SSDA](notebooks/SSDA.ipynb), [Lucius_Guo](notebooks/Lucius_Guo.ipynb), [Copy of Lucius_Guo](notebooks/Copy%20of%20Lucius_Guo.ipynb), [ES&T_ test code generator](notebooks/ES%26T_%20test%20code%20generator.ipynb), and [ONR - BEACON](notebooks/ONR%20-%20BEACON.ipynb). The exact cell source should be consulted to distinguish implemented calls from comments, setup, and linked reference code.

## Losses, optimizers, and training

Framework-specific training code uses common regression and classification objectives, including mean-squared-error-style losses and cross-entropy losses. PyTorch experiments instantiate optimizers such as Adam and SGD; Keras/TensorFlow models use their compile/fit APIs and associated optimizers. CORAL loss and other adaptation-specific objectives are also referenced or implemented in some branches. Exact loss/optimizer pairings vary by experiment and should be checked in the relevant model definition and training cell.

## Hyperparameter search and evaluation

- **Search/tuning:** scikit-learn `GridSearchCV` and `RandomizedSearchCV` are used in multiple experiments; Optuna is referenced in the larger Searcy notebook. Parameter grids and search objectives vary by task and notebook.
- **Validation/evaluation design:** The notebooks include temporal holdouts, train/test splits, cross-validation, per-location/source-target comparisons, and experiments varying target training fractions. Several analysis notebooks aggregate results from saved performance files. Those summaries may not be reproducible without the corresponding local artifacts.
- **Regression metrics:** Prediction and result-analysis include RMSE/root-MSE variants, MSE, MAE, R-squared, and relative/normalized error measures.
- **Classification metrics:** Classification experiments include confusion matrices, accuracy, precision, recall, ROC curves/AUC, and threshold-based scoring.
- **Result analysis:** Performance tables, plots, boxplots, and comparisons across locations, model families, and target-label fractions are prominent in [ONR - results](notebooks/ONR%20-%20results.ipynb), [searcy-2020](notebooks/searcy-2020.ipynb), [Lucius_Guo](notebooks/Lucius_Guo.ipynb), and [Copy of Lucius_Guo](notebooks/Copy%20of%20Lucius_Guo.ipynb).

Metrics and splits are not uniformly standardized across notebooks. Comparisons should be interpreted within the exact notebook's preprocessing, target definition, temporal split, and sampling procedure.
