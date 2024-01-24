The word `aspect`, `namespace` and `sub-ontology` are used interchangeably in the following documentation.

## Workflow
![Workflow_black](https://github.com/BioComputingUP/CAFA-evaluator/assets/3759242/2d917580-0406-4c20-8572-aae37e3105b2)


### Parsing

`Ontology file` - Only the OBO format is accepted. The following rules are applied: 
  - Obsolete terms are always excluded.
  - Only "is_a" and "part_of" relationships are considered. You can modify this behaviour calling `obo_parser` function with the `valid_rel` argument.
  - Cross-aspect (cross-namespace) relationships are always discarded.
  - Alternative term identifiers are automatically mapped to canonical identifiers both in the prediction and ground truth inputs.
  - When information accretion is provided, terms which are not available in the accretion file are 
removed from the ontology.

`Prediction folder` - Prediction files inside the prediction folder are filtered considering only those targets included in the ground truth and only those terms included in the ontology file. If the ground truth contains only annotations from one aspect (e.g. "molecular function"), the evaluation is provided only for that aspect.

### Internal representation and memory usage

- The algorithm stores in memory a Numpy boolean `N x M` array 
(N = number of ground truth targets; M = number of ontology terms of a single aspect)
for each aspect in the ground truth file.

- An array of the same size (rows &le; N), but containing floats (the prediction scores) instead of booleans, 
is stored for each prediction file. Prediction files are processed one by one and the matrix gets reassigned.

### Propagation and topological sorting

Both the predictions and the ground truth annotations are always propagated up to the ontology root(s). 
The tologically sorted list of nodes allows to optimize the propagation process by scanning the prediction and ground
truth matrices only once based on the indexed provided in the sorting vector.

Two propagation strategies are available:
  - `max` scores are propagated considering always the max.
  - `fill` prediction scores are propagated without overwriting the scores assigned to the parents.

<p align="center" width="100%">
    <img align="center" src="https://github.com/BioComputingUP/CAFA-evaluator/assets/3759242/7b04bced-968f-4fd3-984a-9b51445f64fd" width="700">
</p>

### Evaluation

<p align="center" width="100%">
    <img align="center" src="https://github.com/BioComputingUP/CAFA-evaluator/assets/3759242/1de5194f-9c81-4471-8db4-bf672a1a5bf5" width="700">
</p>



## Critical Assessment of protein Function Annotation (CAFA)

### Provious CAFA challanges
In order to replicate CAFA results, you can simply adapt the input files. 
  - *No/partial knowledge* can be reproduced by filtering/splitting the **ground truth file** 
  - In order to exclude specific terms from the analyses, 
e.g. generic "binding" terms, you can directly modify the input **ontology file** 

### CAFA5 / Kaggle
Owing to its reliability and accuracy, the organizers have selected CAFA-evaluator as the official evaluation software
in the [CAFA5 Kaggle](https://www.kaggle.com/competitions/cafa-5-protein-function-prediction) competition. 
In Kaggle the software is executed with the following command:

    cafaeval go-basic.obo prediction_dir test_terms.tsv -ia IA.txt -prop fill -norm cafa -th_step 0.001 -max_terms 500

In the example above the method prediction file should be inside the `prediction_dir` folder and 
evaluated against the `test_terms.tsv` file (not available to participants) containing the ground truth.




### Ontology and topological sorting



   * Ground truth and predictions
   * Information accretion
## Evaluation
   * Normalization
   * Roots
   * Score propagation
   * Thresholds granularity
   * Monotonic curves





