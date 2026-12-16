# Diagnostic

Raisonner de l'extérieur vers l'intérieur et vérifier les hypothèses avant de modifier un environnement.

| Symptôme | Vérification |
|---|---|
| Conteneur arrêté | `docker ps -a`, logs, état et code de sortie dans inspect |
| Service inaccessible | Port publié, écoute du processus, pare-feu, contexte |
| Service introuvable | Réseaux communs, nom DNS, configuration de l'application |
| Données disparues | Montages, volume utilisé, recréation, éventuelle suppression |
| Permission refusée | UID/GID, droits sur l'hôte, configuration du montage |
| Build inattendu | Dockerfile, contexte, .dockerignore, cache et tag |

```sh
docker inspect --format '{{.State.Status}} {{.State.ExitCode}}' NOM
docker inspect --format '{{json .Mounts}}' NOM
docker port NOM
docker logs --tail 100 NOM
```

## Hygiène

- Vérifier le contexte Docker avant chaque opération sensible.
- Ne pas monter docker.sock dans un service non maîtrisé : cela donne potentiellement un contrôle étendu du moteur.
- Éviter privileged et limiter les capacités et privilèges.
- Choisir des images de confiance et maintenir les versions.
- Ne pas publier des ports inutilement, ne pas afficher de secrets dans les journaux.
- Ne pas confondre reconstruction et redémarrage ; les modifications manuelles dans un conteneur ne constituent pas un déploiement reproductible.

[Docker Engine Security](https://docs.docker.com/engine/security/)

## Méthode de diagnostic : une hypothèse, un test, une correction

Ne pas redémarrer, supprimer ou vider les ressources « pour voir » avant d'avoir observé la situation. Toujours vérifier le contexte et le projet.

### Le service web ne répond pas, ou c'est un autre site qui répond

```sh
docker compose ps -a
ss -ltnp 'sport = :8081'
curl -v http://127.0.0.1:8081/
docker compose logs --tail 100 web
```

Created signifie que le conteneur a été créé sans être en cours d'exécution. Lire l'erreur retournée par `up` ; si le port est déjà utilisé, ne pas arrêter le service existant sans raison. Changer le port côté hôte dans Compose et appliquer avec `up -d`. Si le serveur écoute bien à l'intérieur, vérifier l'adresse hôte, le firewall, les proxies et la famille IP.

### Le service fonctionne depuis l'hôte mais pas depuis un autre conteneur

- Vérifier les réseaux et leurs membres avec `docker network inspect NOM`.
- Tester le nom de service (DNS), puis le port **interne** ; un conteneur sur le réseau commun ne réutilise normalement pas le port publié de l'hôte.
- Vérifier l'URL, le serveur qui écoute dans le conteneur, et les logs. Ne pas confondre résolution DNS et disponibilité applicative.

### La modification de code n'apparaît pas

Est-ce un bind mount, ou un COPY dans une image ? Dans le premier cas vérifier le montage et les éventuels caches applicatifs. Dans le second cas reconstruire puis redéployer. `restart` ne suffit pas.

### Les données ont disparu après un redéploiement

Vérifier si les fichiers étaient dans le montage ou dans la couche d'écriture, et identifier réellement le volume attaché. Une suppression via `down -v` peut effacer les volumes non externes du projet. Ne pas tenter de réparer avec des suppressions supplémentaires ; préserver les restes et les sauvegardes.

[Exemples complets](compose.md) · [Administration et socket Docker](administration.md)
