# Contributing to pylst

Thank you for your interest in pylst. Contributions of all kinds are welcome:
bug reports, questions, documentation fixes, new LST or emissivity
algorithms, and examples.

## Reporting bugs and asking questions

Open an issue at <https://github.com/Azad77/pylst/issues>. For bugs, please
include:

- your pylst version (`python -c "import pylst; print(pylst.__version__)"`),
  Python version and operating system;
- a minimal code example that reproduces the problem;
- the full error message, and what you expected to happen.

## Contributing code

1. Fork the repository and create a branch for your change.
2. Install in editable mode with test dependencies:

   ```bash
   pip install -e .
   pip install pytest geopandas rasterstats
   ```

3. Make your change. New algorithms should be registered in
   `pylst/temperature/lst_registry.py` or `pylst/emissivity/registry.py`,
   cite the original publication in the docstring, and come with tests.
4. Run the tests: `pytest -q tests`
5. Open a pull request describing what you changed and why.

All pull requests are tested automatically on Python 3.10–3.13.

## Code of conduct

Please be respectful and constructive in issues and pull requests. Harassment
or abusive behaviour is not tolerated.
