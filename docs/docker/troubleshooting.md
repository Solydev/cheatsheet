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
