# Model Evaluation Results

The model was evaluated on four standard Camouflaged Object Detection datasets.

| Dataset | S-measure | wF-measure | MAE | max F-measure |
|---------|----------:|-----------:|----:|--------------:|
| CAMO | 0.8121 | 0.7486 | 0.0733 | 0.7984 |
| CHAMELEON | 0.9012 | 0.8504 | 0.0267 | 0.8817 |
| COD10K | 0.8307 | 0.7218 | 0.0326 | 0.7739 |
| NC4K | 0.8510 | 0.7880 | 0.0444 | 0.8328 |

## Metrics

- **S-measure**: Measures structural similarity between prediction and ground truth.
- **wF-measure**: Weighted F-measure balancing precision and recall.
- **MAE**: Mean Absolute Error (lower is better).
- **E-measure**: Enhanced alignment metric.
- **F-measure**: Harmonic mean of precision and recall.

## Observations

- Best S-measure: **CHAMELEON (0.9012)**
- Lowest MAE: **CHAMELEON (0.0267)**
- Best weighted F-measure: **CHAMELEON (0.8504)**
- Overall, the model performed consistently across all benchmark datasets.
