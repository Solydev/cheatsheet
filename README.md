# Solydev Cheatsheets

[Docker — démarrer et réviser](docs/docker/index.md) · [Commandes](docs/docker/commands.md) · [Culture et playlist](docs/docker/culture.md)

Site : https://solydev.github.io/cheatsheet/ après activation de Pages.

## Local

```sh
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
mkdocs build --strict
mkdocs serve
```

GitHub Pages : Settings > Pages > Source : GitHub Actions, puis lancer le workflow Build and publish MkDocs. Contenu public générique, sans données internes ni individuelles.
