# python_test

![PyPI version](https://img.shields.io/pypi/v/python_package.svg)

Paquete base de Python

* [GitHub](https://github.com/yex-lab/python_package/) | [PyPI](https://pypi.org/project/python_package/) | [Documentation](https://yex-lab.github.io/python_package/)
* Created by [Yex Bernal](https://audrey.feldroy.com/) | GitHub [@yex-lab](https://github.com/yex-lab) | PyPI [@yex-lab](https://pypi.org/user/yex-lab/)
* MIT License

## Features

* TODO

## Documentation

Documentation is built with [Zensical](https://zensical.org/) and deployed to GitHub Pages.

* **Live site:** https://yex-lab.github.io/python_package/
* **Preview locally:** `just docs-serve` (serves at http://localhost:8000)
* **Build:** `just docs-build`

API documentation is auto-generated from docstrings using [mkdocstrings](https://mkdocstrings.github.io/).

Docs deploy automatically on push to `main` via GitHub Actions. To enable this, go to your repo's Settings > Pages and set the source to **GitHub Actions**.

## Development

To set up for local development:

```bash
# Clone your fork
git clone git@github.com:your_username/python_package.git
cd python_package

# Install in editable mode with live updates
uv tool install --editable .
```

This installs the CLI globally but with live updates - any changes you make to the source code are immediately available when you run `src`.

Run tests:

```bash
uv run pytest
```

Run quality checks (format, lint, type check, test):

```bash
just qa
```

## Author

python_test was created in 2026 by Yex Bernal.

Built with [Cookiecutter](https://github.com/cookiecutter/cookiecutter) and the [audreyfeldroy/cookiecutter-pypackage](https://github.com/audreyfeldroy/cookiecutter-pypackage) project template.
