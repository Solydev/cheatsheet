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
