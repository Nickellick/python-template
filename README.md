# Python typical project template (boilerplate)

## Install and setup
Poetry is used as package management system. You can find it and installation guide at [Poetry official site](https://python-poetry.org/docs/)

### Variant A. Initializing poetry for app usage only
Installing from poetry is pretty simple. Just type
```
poetry install --without dev
```
at the project directory


### Variant B. Initializing poetry for app development
If you want to develop something execute this command:
```
poetry install --with dev
```
And don't forget to install pre-commit hook
```
pre-commit install
```
All rules for our tools available in `pyproject.toml` and `.pre-commit-config.yaml`