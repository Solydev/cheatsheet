# Dockerfile

```dockerfile
FROM nginx:alpine
COPY index.html /usr/share/nginx/html/index.html
EXPOSE 80
```

Créer un fichier index.html à côté du Dockerfile, puis :

```sh
docker build -t sd-demo:dev .
docker run --rm -p 127.0.0.1:8080:80 sd-demo:dev
```

| Instruction | Rôle |
|---|---|
| FROM | Image de base |
| RUN | Commande lors du build |
| COPY | Copie depuis le contexte ou un autre stage |
| WORKDIR | Répertoire de travail |
| ENV | Variable persistante dans la configuration |
| ARG | Paramètre de build ; pas pour les secrets |
| USER | Utilisateur d'exécution des instructions suivantes |
| EXPOSE | Métadonnée de port ; ne publie pas de port |
| ENTRYPOINT | Exécutable principal |
| CMD | Commande par défaut ou arguments par défaut d'ENTRYPOINT |

Préférer la forme exec JSON pour les processus principaux. Le build context détermine les fichiers accessibles à COPY ; `.dockerignore` réduit le contexte. Organiser les étapes stables avant les fichiers changeant souvent pour améliorer l'utilisation du cache. Les builds multi-stage séparent les outils de compilation de l'image finale.

Ne pas placer de secrets dans le Dockerfile, les ARG ou les couches. Utiliser les mécanismes de secrets adaptés ; choisir une base maintenue, limiter les privilèges et maîtriser les versions.

[Référence Dockerfile](https://docs.docker.com/reference/dockerfile) · [Bonnes pratiques](https://docs.docker.com/build/building/best-practices/)

## Comprendre ce qui se passe au build

- `FROM` désigne la base ; `COPY` intègre les fichiers présents dans le contexte (ou provenant d'un stage spécifié) dans l'image.
- `RUN` exécute une commande pendant la construction, pas au lancement du conteneur.
- `CMD` et `ENTRYPOINT` concernent le processus au démarrage de l'instance.
- `EXPOSE` documente le port prévu, mais ne configure ni l'écoute du serveur ni la publication vers l'hôte.

Dans `docker build -t sd-demo:dev .`, le point final est le contexte de build, ici le dossier courant. Le tag local sert ensuite à choisir l'image avec `docker run`. Le cache réutilise les résultats dont les entrées sont toujours valides ; une modification du fichier copié invalide l'étape COPY concernée et potentiellement les suivantes.

## Développement vs livraison

| Mode | Que se passe-t-il si index.html change sur l'hôte ? |
|---|---|
| Bind mount de website/ dans Nginx | La modification est visible lors d'une nouvelle lecture |
| Dockerfile COPY website/ | Il faut reconstruire l'image, puis recréer le conteneur |

Redémarrer un conteneur ne reconstruit pas son image ! Avec Compose : `docker compose up -d --build web`. La reproductibilité exige aussi de maîtriser la version de l'image de base, les dépendances et la configuration — un tag mutable n'est pas une garantie.

Voir le [lab progressif Dockerfile + Compose](compose.md).
