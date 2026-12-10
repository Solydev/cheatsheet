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
