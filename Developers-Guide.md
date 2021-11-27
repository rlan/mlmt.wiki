This project uses [poetry](https://python-poetry.org) for package management and development.

# Initial development environment setup

1. Install [poetry](https://python-poetry.org).
2. Clone this repo.
3. At the root folder of this repo,

```sh
poetry shell
```

4. Install dependencies:

```sh
poetry install
```

# Activate development environment

To start a development session, at the root folder of this repo,

```sh
poetry shell
```

This project uses [git-flow](https://danielkummer.github.io/git-flow-cheatsheet/) for managing development.


# Testing

If dependencies (pyproject.toml) are modified,

```sh
poetry update
```

To test interactively,

```sh
poetry run python
```

# Publish to PyPi

```sh
poetry build
poetry publish
```
