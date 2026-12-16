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

## Source et destination d'un montage

La syntaxe courte est toujours `source:destination[:options]`.

- Bind mount : `-v /chemin/hote:/data`. La source est un chemin sur l'hôte du **daemon** Docker ; la destination est un chemin dans le conteneur.
- Volume nommé : `-v sd-demo-data:/data`. La source est un nom géré par Docker, pas un chemin hôte choisi par l'utilisateur.

Un même volume peut être monté sous `/data` dans un conteneur et sous `/documents` dans un autre. Le chemin interne est libre : les données restent les mêmes. Deux processus qui écrivent simultanément doivent gérer la concurrence ; deux instances d'un SGBD partageant directement le même répertoire de données sont généralement une mauvaise idée hors mécanisme expressément supporté.

### Quel stockage choisir ?

| Cas | Choix habituel | Raison |
|---|---|---|
| Code modifié depuis un IDE local | Bind mount | Les modifications hôte sont visibles par le conteneur |
| Données applicatives ou DB | Volume nommé | Cycle de vie séparé du conteneur |
| Fichier temporaire, jetable | Couche d'écriture ou tmpfs | Pas besoin de persistance |
| Application à distribuer | Dockerfile COPY | Les fichiers font partie de l'image livrée |

`:ro` rend le montage accessible en lecture seule depuis le conteneur ; il ne rend pas les fichiers de l'hôte immuables. SELinux peut nécessiter un étiquetage adapté (`:z` partagé ou `:Z` privé sur montage dédié). Ne pas relabelliser des répertoires système ni désactiver la protection pour contourner un refus.

## Réseau : trois points de vue différents

1. Hôte : `curl http://127.0.0.1:8081` vers un port publié.
2. Conteneur sur réseau commun : joindre le nom du service et son port interne, p. ex. `wget -qO- http://web:80`.
3. Conteneur : `localhost` désigne son propre espace réseau (hors modes de partage particuliers).

Un port publié n'est pas nécessaire pour que deux services d'un même réseau Compose se parlent. En production, une architecture frontend/backend peut utiliser deux réseaux : le reverse proxy et l'application sont sur le réseau frontend, l'application et la DB sur backend. L'application est sur les deux ; la DB n'a pas besoin d'un port publié si aucun client externe n'en a besoin.

[Lab Compose](compose.md) : vérifier ces principes par des requêtes HTTP, puis supprimer le port publié et tester de nouveau.
