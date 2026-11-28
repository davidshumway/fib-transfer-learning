# Third-party code and research references

This document records upstream research implementations, software dependencies, and other external resources referenced or incorporated during the research.

The inventory distinguishes external software usage from source code copied or adapted within the archived notebooks. External references document the research process and provide attribution to upstream projects. Incorporated implementations remain subject to their respective licenses or redistribution permissions.

Third-party license texts are preserved in the [licenses/](licenses/) directory where applicable. These licenses apply to the identified third-party material and do not establish licensing terms for the entire research collection.

### Usage and review classifications

- **External:** Research reference, external dependency, or externally cloned or executed software; no upstream implementation identified as being redistributed.
- **Incorporated:** Copied or adapted upstream source code included within the notebook collection.
- **Permission pending:** Incorporated source code for which redistribution permission has been requested or remains to be established.
- **Review pending:** Additional investigation is required to establish the nature of reuse or applicable terms.

Licensing information reflects the available upstream documentation and source-level review. Historical versions and file-specific terms may differ.

## Likely code, implementation, or tutorial sources

| Upstream repository | Associated publication or project | Affected notebooks | Status |
| --- | --- | --- | --- |
| [clear-water](https://github.com/Chicago/clear-water) | City of Chicago beach *E. coli* prediction project; notebook uses it as a comparison/reference. | [Lucius_Guo](notebooks/Lucius_Guo.ipynb), [Copy of Lucius_Guo](notebooks/Copy%20of%20Lucius_Guo.ipynb) | R.E.E. |
| [wq-models-high-frequency-data](https://github.com/rtsearcy/wq-models-high-frequency-data) | Research code associated with Searcy and Boehm's high-frequency water-quality prediction work. | [searcy-2020](notebooks/searcy-2020.ipynb), [exp2](notebooks/exp2.ipynb), [experimental](notebooks/experimental.ipynb), [ONR - datasets](notebooks/ONR%20-%20datasets.ipynb), [SEDA](notebooks/SEDA.ipynb) | Early replication and extension experiments incorporate attributed portions of upstream preprocessing and model code. Subsequent experiments were largely independently implemented. No explicit upstream software license identified; redistribution permission remains pending for copied and adapted implementation code. |
| [Graph-WaveNet](https://github.com/sshleifer/Graph-WaveNet) | Wu et al., “Graph WaveNet for Deep Spatial-Temporal Graph Modeling,” IJCAI 2019. | [ONR - ML1](notebooks/ONR%20-%20ML1.ipynb) | R.E.E |
| [RE-Net](https://github.com/INK-USC/RE-Net) | Recurrent Event Network for reasoning over temporal knowledge graphs (repository-linked research implementation). | [ONR - ML1](notebooks/ONR%20-%20ML1.ipynb) | R.E.E |
| [CyGNet](https://github.com/CunchaoZ/CyGNet) | CyGNet temporal knowledge graph completion project. | [ONR - ML1](notebooks/ONR%20-%20ML1.ipynb), [exp2](notebooks/exp2.ipynb) | R.E.E. |
| [de-simple](https://github.com/BorealisAI/de-simple) | Simple temporal knowledge graph forecasting implementation (repository-linked research project). | [ONR - ML1](notebooks/ONR%20-%20ML1.ipynb) | R.E.E. |
| [HyTE](https://github.com/malllabiisc/HyTE) | Dasgupta et al., “HyTE: Hyperplane-based Temporally aware Knowledge Graph Embedding,” EMNLP 2018. | [ONR - ML1](notebooks/ONR%20-%20ML1.ipynb) | R.E.E. |
| [SpaceTimeFormer](https://github.com/QData/spacetimeformer) | Grigsby et al., “Long-Range Transformers for Dynamic Spatiotemporal Forecasting,” arXiv:2109.12218. | [exp2](notebooks/exp2.ipynb) | R.E.E. |
| [DeepLatte](https://github.com/knowledge-computing/deeplatte-fine-scale-prediction) | DeepLatte fine-scale prediction project (paper details should be confirmed from its upstream README). | [exp2](notebooks/exp2.ipynb) | R.E.E. |
| [PE-GNN](https://github.com/konstantinklemmer/pe-gnn) | Klemmer, Safir, and Neill, “[Positional Encoder Graph Neural Networks for Geographic Data](https://proceedings.mlr.press/v206/klemmer23a.html),” AISTATS 2023. | [searcy-2020](notebooks/searcy-2020.ipynb) | Upstream training-loop implementation adapted for environmental datasets, alternative graph neural network architectures, and experimental configurations. No explicit upstream software license identified; redistribution permission pending. |
| [AdaTime](https://github.com/emadeldeen24/AdaTime) | Deep domain adaptation for time-series classification benchmark/project. | [searcy-2020](notebooks/searcy-2020.ipynb) | R.E.E. |
| [SASA](https://github.com/DMIRLAB-Group/SASA), [SASA-pytorch](https://github.com/DMIRLAB-Group/SASA-pytorch) | Time Series Domain Adaptation via Sparse Associative Structure Alignment, AAAI 2021. | [searcy-2020](notebooks/searcy-2020.ipynb) | TensorFlow model architecture, data transformation, batch generation, and training code adapted for environmental time-series regression and cross-location domain adaptation. Adaptations include TensorFlow compatibility updates, Sparsemax integration, and regression-specific training and evaluation. No explicit upstream software license identified; redistribution permission pending. |
| [DeCoTa](https://github.com/LoyoYang/DeCoTa) | Yang et al., “[Deep Co-Training with Task Decomposition for Semi-Supervised Domain Adaptation](https://openaccess.thecvf.com/content/ICCV2021/html/Yang_Deep_Co-Training_With_Task_Decomposition_for_Semi-Supervised_Domain_Adaptation_ICCV_2021_paper.html),” ICCV 2021. | [SSDA](notebooks/SSDA.ipynb) | Upstream methods and training-loop implementation adapted for environmental prediction and cross-location semi-supervised domain adaptation. Experiments include modifications to the implementation and alternative training configurations. No explicit upstream software license identified; redistribution permission pending. |
| [Transfer-Learning-Library](https://github.com/thuml/Transfer-Learning-Library) | Transfer Learning Library research software and associated papers. | [SSDA](notebooks/SSDA.ipynb) | R.E.E. |
| [recurrence-plot](https://github.com/laszukdawid/recurrence-plot) | Python recurrence plot package/project. | [SSDA](notebooks/SSDA.ipynb) | R.E.E. |
| [kglab](https://github.com/DerwenAi/kglab) | Knowledge graph abstraction library/project. | [ONR - ML1](notebooks/ONR%20-%20ML1.ipynb), [ONR - example BEACON (14-19)](ONR%20-%20example%20BEACON%20(14-19).ipynb), [kglab onr](notebooks/kglab%20onr.ipynb) | R.E.E. |
| [PyKEEN](https://github.com/pykeen/pykeen) | PyKEEN knowledge graph embedding framework; see its upstream paper/software citation. | [ONR - sg-distmult _ dgl _ AMIE TSVs](notebooks/ONR%20-%20sg-distmult%20_%20dgl%20_%20AMIE%20TSVs.ipynb) | R.E.E. |
| [pytorch_cluster](https://github.com/rusty1s/pytorch_cluster) | PyTorch Cluster graph-learning utilities. | [searcy-2020](notebooks/searcy-2020.ipynb) | Selected utility methods and K-nearest-neighbor graph construction code adapted for spatial graph construction and environmental prediction experiments. Licensed under [MIT](licenses/pytorch-cluster-LICENSE.txt). |
| [SSD.PyTorch](https://github.com/amdegroot/ssd.pytorch) | PyTorch SSD object-detection implementation; the notebook links an issue rather than identifying a publication. | [SSDA](notebooks/SSDA.ipynb) | R.E.E. |
| [TemporalKGTeam/tkg-framework](https://github.com/TemporalKGTeam/tkg-framework) | Temporal knowledge graph framework (specific associated paper not identified in the notebook). | [ONR - JenaGeoSPARQL](notebooks/ONR%20-%20JenaGeoSPARQL.ipynb) | R.E.E. |
| [KGen](https://github.com/davidshumway/KGen) | Repository authored under the same account; notebook provides a clone reference. | [ONR - kgen](notebooks/ONR%20-%20kgen.ipynb) | R.E.E. |
| [ADAPT](https://github.com/adapt-python/adapt), [original repository](https://github.com/antoinedemathelin/adapt) | Domain adaptation software, including CORAL and other supervised and unsupervised adaptation methods. | [Copy of Lucius_Guo](notebooks/Copy%20of%20Lucius_Guo.ipynb), [exp2](notebooks/exp2.ipynb), [searcy-2020](notebooks/searcy-2020.ipynb) | Selected domain adaptation implementation code, including CORAL, adapted for environmental prediction and cross-location transfer learning experiments. Licensed under [BSD-2-Clause](licenses/adapt-LICENSE.txt). |

- R.E.E.: Reference only, External dependency, Externally cloned or executed
- Other: Adapted source code included, Copied source code included

## Other repository references to review

These appear as dependencies, query engines, data resources, or implementation references. Confirm whether notebook source or output includes redistributed code/data beyond a URL or invocation.

| Upstream | Affected notebooks | Review note | Status |
| --- | --- | --- | --- |
| [RDFLib](https://github.com/RDFLib/rdflib) | [kglab onr](notebooks/kglab%20onr.ipynb), [ONR - datasets](notebooks/ONR%20-%20datasets.ipynb), [ONR - example BEACON (14-19)](ONR%20-%20example%20BEACON%20(14-19).ipynb), [ONR - JenaGeoSPARQL](notebooks/ONR%20-%20JenaGeoSPARQL.ipynb) | Dependency/documentation link; verify version and license if bundling code. | R.E.E. |
| [unit-ontology](https://github.com/bio-ontology-research-group/unit-ontology) | [kglab onr](notebooks/kglab%20onr.ipynb), [ONR - decision tree](notebooks/ONR%20-%20decision%20tree.ipynb), [ONR - example BEACON (14-19)](ONR%20-%20example%20BEACON%20(14-19).ipynb) | External ontology resource used in semantic data experiments. Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). | R.E.E. |
| [AMIE](https://github.com/lajus/amie) | [ONR - Jena-FRS-NationalSingle](notebooks/ONR%20-%20Jena-FRS-NationalSingle.ipynb) | External JAR/tool reference; verify license if bundling the binary. | R.E.E. |
| [TripleBit](https://github.com/greatsky13/TripleBit) | [ONR - JenaGeoSPARQL](notebooks/ONR%20-%20JenaGeoSPARQL.ipynb) | Query-engine reference; verify upstream license if code is included. | R.E.E. |
| [shp2geosparql](https://github.com/jasaavedra/shp2geosparql), [TripleGeo](https://github.com/GeoKnow/TripleGeo), [GeoTriples](https://github.com/LinkedEOData/GeoTriples) | [ONR - wq-STORET14](notebooks/ONR%20-%20wq-STORET14.ipynb) | Geospatial conversion tools referenced. | R.E.E. |
| [ROBOT](https://github.com/ontodev/robot) | [ONR ontology](notebooks/ONR%20ontology.ipynb) | External JAR/tool reference; verify license if bundling the binary. | R.E.E. |
| [GenerativeMTD](https://github.com/jsivaku1/GenerativeMTD) | [ONR - BEACON](notebooks/ONR%20-%20BEACON.ipynb) | Clone reference; establish whether any code was used and verify license. | R.E.E. |
| [C-Mixup](https://github.com/huaxiuyao/C-Mixup) | [ONR - results](notebooks/ONR%20-%20results.ipynb) | Clone reference; establish whether any code was used and verify license. | R.E.E. |
| [keras-losses](https://github.com/CyberZHG/keras-losses) | [searcy-2020](notebooks/searcy-2020.ipynb) | CORAL loss implementation |  [MIT](licenses/keras-losses-LICENSE.txt); Copyright (c) 2018 Zhao HG. |
| [sic-json](https://github.com/rageycomma/sic-json) | [ONR - datasets](notebooks/ONR%20-%20datasets.ipynb) | SIC code data reference; check source and data terms before redistributing any downloaded data. | R.E.E. |
| [Orca](https://github.com/plotly/orca) | [ONR - map](notebooks/ONR%20-%20map.ipynb) | External binary/tool download reference; verify terms if bundling. | R.E.E. |

- R.E.E.: Reference only, External dependency, Externally cloned or executed
- Other: Adapted source code included, Copied source code included

## Ontologies and terminology resources

The ROWIO ontology artifacts incorporate terminology, classes, annotations,
relationships, and logical axioms from existing biomedical and environmental
ontologies. These resources remain subject to their respective licensing,
attribution, and redistribution requirements.

| Resource | Namespace or identifier | Nature of reuse | License / status |
|---|---|---|---|
| UMLS Metathesaurus | UMLS CUI | Retrieved concepts and associated terminology | Review pending |
| UMLS Semantic Types | STY | Semantic categorization and class hierarchy | Review pending |
| Basic Formal Ontology | BFO | Reused ontology content | Review pending |
| Exposure Ontology | ExO | Reused ontology content | Review pending |
| Infectious Disease Ontology | IDO | Reused ontology content | Review pending |

## Publication references cited by URL

- PE-GNN paper: [PMLR proceedings page](https://proceedings.mlr.press/v206/klemmer23a.html).
- Sparsemax algorithm: [arXiv:1602.02068](https://arxiv.org/abs/1602.02068), cited in `searcy-2020.ipynb`.
- Deep CORAL: [arXiv:1607.01719](https://arxiv.org/abs/1607.01719), cited in `searcy-2020.ipynb`.
- ROBOT: [BMC Bioinformatics](https://link.springer.com/article/10.1186/s12859-019-3002-3).

