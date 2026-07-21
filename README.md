# FinIQ Product 1 — Stage 5.1 Evidence-Aware Validation

This corrects the Stage 5 scorecard so synthetic ground truth is not confused with what FinIQ can safely prove from available evidence.

Validation outcomes:
- CORRECT: derived state matches synthetic truth.
- EVIDENCE_CONSTRAINED: truth indicates completion, but terminal evidence is not safely attributable; FinIQ correctly withholds completion.
- TRUE_MISCLASSIFICATION: available/accepted evidence and derived state disagree in a way not explained by evidence constraint.
- FALSE COMPLETIONS: separately counted as a critical safety/control metric.

Important: these are controlled synthetic-test metrics, not production performance claims.

Upload app.py, requirements.txt, README.md and data/ to GitHub root.
Streamlit main file: app.py.
Product 2 remains out of scope.
