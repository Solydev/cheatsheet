# Commandes essentielles

## Observer avant d'agir

| Commande | Effet |
|---|---|
| `docker version` | Versions client et serveur |
| `docker context show` | Contexte actif |
| `docker info` | Configuration du moteur |
| `docker ps` / `docker ps -a` | Conteneurs actifs / tous |
| `docker images` | Images locales |
| `docker logs --tail 100 NOM` | Journaux récents |
| `docker inspect NOM` | Configuration et état détaillés |
| `docker stats --no-stream` | Ressources consommées |
| `docker system df` | Occupation disque |

## Cycle de vie

| Commande | Effet |
|---|---|
| `docker pull IMAGE` | Télécharger une image |
| `docker run -d --name demo IMAGE` | Créer puis démarrer |
| `docker stop demo` | Demander l'arrêt |
| `docker start demo` | Redémarrer un conteneur existant arrêté |
| `docker restart demo` | Arrêter puis redémarrer |
| `docker exec -it demo sh` | Exécuter un shell dans un conteneur actif, s'il existe |
| `docker rm demo` | Supprimer un conteneur arrêté |
| `docker build -t demo:dev .` | Construire depuis le contexte courant |

Options de run : `--rm` (suppression automatique à l'arrêt), `-d` (arrière-plan), `-it` (terminal interactif), `-p` (publication de port), `-e` (variable), `--mount` (montage).

!!! warning "Nettoyage"
    Éviter les commandes globales de prune sur un environnement partagé. Vérifier la cible, les données et le contexte avant toute suppression. Les commandes de suppression de volumes peuvent détruire des données.

[Référence CLI](https://docs.docker.com/reference/cli/docker/)

## Lire une commande au lieu de la mémoriser

```sh
docker run -d --name sd-demo-web \
  -p 127.0.0.1:8081:80 \
  -v "$(pwd)/website:/usr/share/nginx/html:ro" \
  nginx:alpine
```

| Morceau | Pourquoi ? |
|---|---|
| `docker run` | Nouvelle instance, contrairement à `start` |
| `-d` | Détaché du terminal |
| `--name sd-demo-web` | Nom manipulable ensuite |
| `-p 127.0.0.1:8081:80` | Port hôte 8081, conteneur 80, écoute locale |
| `-v source:destination:ro` | Monter un répertoire hôte dans le conteneur en lecture seule |
| `nginx:alpine` | Image de départ |

Exemple de lecture uniquement : préparer le dossier website, vérifier nom et port libres, adapter les droits et SELinux avant de le lancer. Ne pas monter un dossier arbitraire avec des données utiles.

## Quelle commande pour quel besoin ?

- Je veux examiner ce qui tourne, même arrêté : `docker ps -a`.
- Je veux voir ce qui s'est produit au démarrage : `docker logs --tail 100 NOM`.
- Je veux comprendre la configuration réelle : `docker inspect NOM`.
- Je veux entrer dans un conteneur actif pour diagnostiquer : `docker exec -it NOM sh` (ou bash si présent).
- Je veux connaître son réseau : `docker network ls`, `docker network inspect NOM`.
- Je veux vérifier d'où proviennent les fichiers persistants : `docker inspect --format '{{json .Mounts}}' NOM`.
- Je veux redéployer un projet Compose versionné : voir [Compose](compose.md), ne pas recréer ses ressources à la main.

## Arrêter, redémarrer, recréer

`stop` arrête le processus ; `start` relance la même instance ; `restart` combine les deux. `rm` supprime le conteneur. Un nouveau `run` crée une nouvelle instance, à partir de l'image spécifiée. N'utiliser `rm` que sur une cible identifiée dont les données importantes sont sauvegardées.
