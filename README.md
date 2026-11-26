# ML Dashboard

A CSV classification prototype with a FastAPI backend.

## Current workflow

1. Accept a CSV upload.
2. Read the dataset with pandas.
3. Treat the final column as the classification target.
4. One-hot encode categorical input features.
5. Encode text target labels when applicable.
6. Split data into 80% training and 20% testing.
7. Train a scikit-learn RandomForestClassifier.
8. Return dataset dimensions and held-out test accuracy.

## Limitations

- The target is currently the final column.
- The implementation uses a fixed classification algorithm.
- Regression and automatic model selection are not implemented
  in the inspected workflow.
- Missing values, unsuitable targets, small datasets, and
  high-cardinality inputs need explicit validation.
- Runtime behavior and deployment status require verification.

No universal accuracy or production-readiness claim is made.
