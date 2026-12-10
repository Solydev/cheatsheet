# Solydev Cheatsheets

Référentiels techniques publics, en français, avec commandes et termes techniques en anglais.

- [Docker — démarrer et réviser](docs/docker/index.md)
- [Docker — commandes essentielles](docs/docker/commands.md)
- [Docker — culture, vidéos et lectures](docs/docker/culture.md)

Site MkDocs : https://solydev.github.io/cheatsheet/ (après activation de GitHub Pages).

Contenus génériques uniquement ; aucune information interne, aucun résultat individuel.

## Développement local

```sh
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
mkdocs build --strict
mkdocs serve
```
