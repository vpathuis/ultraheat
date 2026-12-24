# ultraheat

Python library that reads Landis+Gyr Ultraheat heat meters (UH50, T550) through an IR reader. Published on PyPI as
`ultraheat-api`. This repository is public.

- `ultraheat_api/`: the package. `ultraheat_reader.py` reads a real meter, `file_reader.py` reads a saved
  response, `response.py` parses it.
- `tests/`: tests with dummy meter responses.

## Testing

    pip install . pytest
    python -m pytest -q

CI runs this on every supported Python version (see `.github/workflows/test.yml`).

## Rules

- Never read a real meter without asking: every reading costs about 30 minutes of its battery life.
- Other projects depend on the public API. Do not rename or remove fields or functions without asking.
- Test data must not contain a real device or ownership number. Use dummy values.
- Never read or commit `.pypirc`, tokens or other credentials.
- Merging, tagging and releasing are done by the maintainer. The tag is the version; see "Releasing" in
  `README.md`.
- Do not delete branches: users test changes from them.
- Code, commits and documentation are in English.
