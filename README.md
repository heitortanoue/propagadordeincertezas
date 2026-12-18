# Uncertainty Propagator

Python CLI tools for calculating error/uncertainty propagation in laboratory measurements, used in Physics I & II and General Chemistry labs.

## Files

- `incertezas.py`: Interactive uncertainty propagation calculator supporting:
  - Addition (`a + b`), subtraction (`a - b`), multiplication (`a * b`), division (`a / b`)
  - Scalar multiplication (`c * a`) and power (`a^c`)
  - Trigonometric functions (`cos(a)`, `sin(a)` in radians)
  - Logarithm (`log_c(a)`) and exponential (`c^a`)
  - Chaining calculations using the previous result in memory, with automatic rounding based on uncertainty magnitude.
- `regressaolinear.py`: Computes linear regression coefficient uncertainties (`delta_a` and `delta_b`) for $y = ax + b$ given $(x, y)$ data pairs.

## Usage

Requires Python 3 (uses only the built-in `math` module).

```bash
python3 incertezas.py
```

or for linear regression uncertainty:

```bash
python3 regressaolinear.py
```
