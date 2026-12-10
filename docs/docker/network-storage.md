# Réseau et stockage

## Réseau

- Un réseau bridge personnalisé permet la communication entre conteneurs et la résolution de noms par DNS.
- `localhost` dans un conteneur désigne normalement ce conteneur, pas l'hôte ni un autre service.
- `-p 127.0.0.1:8080:80` publie le port 80 du conteneur sur le port 8080 de la boucle locale de l'hôte.
- `EXPOSE` ne publie rien à lui seul.
- Le mode host sur Linux partage le namespace réseau de l'hôte ; il réduit l'isolation réseau.

```sh
docker network ls
docker network inspect NOM
```

## Stockage

| Type | Après suppression du conteneur |
|---|---|
| Couche inscriptible | Perdue |
| Volume nommé | Conservé sauf suppression explicite ou opération qui le supprime |
| Bind mount | Fichiers de l'hôte conservés |

```sh
docker volume create sd-demo-data
docker run --rm --mount type=volume,source=sd-demo-data,target=/data alpine sh -c 'echo hello > /data/test'
docker run --rm --mount type=volume,source=sd-demo-data,target=/data alpine cat /data/test
docker volume rm sd-demo-data
```

Le dernier ordre supprime les données du volume de démonstration ; ne l'exécuter que si elles sont inutiles. Employer un nom libre. Pour un bind mount, indiquer un chemin hôte existant et considérer les permissions et UID/GID. Un montage masque le contenu préexistant au point de montage.

[Networking](https://docs.docker.com/engine/network/) · [Storage](https://docs.docker.com/engine/storage/)
