# Docker — fondamentaux

Docker permet de construire, distribuer et exécuter des applications conteneurisées.

| Terme | À retenir |
|---|---|
| Image | Artefact immuable identifié par son contenu ; contient des couches et une configuration. |
| Conteneur | Instance d'une image avec configuration et couche inscriptible propres ; peut être arrêté. |
| Registre | Service qui distribue et stocke les images, par exemple Docker Hub. |
| Tag | Nom de version mutable, tel que `nginx:alpine`. |
| Digest | Identifiant cryptographique d'un contenu précis. |
| Dockerfile | Recette de construction d'une image. |
| Compose | Description déclarative de services, réseaux et volumes. |

## Conteneur vs machine virtuelle

Sur Linux natif, les conteneurs partagent le noyau de l'hôte. Une VM possède son propre noyau invité. Les namespaces isolent certaines vues du système ; les cgroups contrôlent et comptabilisent les ressources. L'isolation d'un conteneur n'est pas une garantie de sécurité absolue.

La CLI Docker communique avec le daemon Docker Engine ; celui-ci s'appuie généralement sur containerd et un runtime OCI tel que runc pour exécuter les processus. Le processus principal du conteneur détermine son cycle de vie.

## Premier essai local

```sh
docker version
docker context show
docker run --rm hello-world
docker run -d --name sd-demo-web -p 127.0.0.1:8080:80 nginx:alpine
curl http://127.0.0.1:8080/
docker logs sd-demo-web
docker rm -f sd-demo-web
```

Utiliser un contexte de test et un nom/port libres. Le port est publié uniquement sur la boucle locale. Les tags des exemples sont mutables ; en production, appliquer la politique de versionnement et de sécurité de l'organisation.

## Questions de révision

1. Que se passe-t-il si le processus principal s'arrête ?
2. Deux conteneurs issus d'une même image partagent-ils leurs fichiers modifiés ?
3. Pourquoi un tag ne garantit-il pas la reproductibilité ?
4. Quelle différence entre `docker run` et `docker start` ?

[Documentation officielle : parcours Docker](https://docs.docker.com/learn/paths/get-started-with-docker-containers/)

## Le fil rouge : du code au service qui tourne

```text
Dockerfile + fichiers de build
              | docker build
              v
            image ------- docker push/pull ------ registre
              | docker run
              v
           conteneur  -----> processus principal
              |
              +-- couche d'écriture (propre à l'instance)
              +-- montages éventuels (données externes)
```

- **Construire** une image n'exécute pas l'application en production.
- **Lancer** une image crée une nouvelle instance, avec sa propre couche d'écriture.
- **Arrêter** le conteneur n'efface pas cette couche ; le **supprimer** l'efface.
- Un tag est un pointeur mutable : `latest` ne veut pas dire que l'image se met à jour toute seule. Un digest identifie un contenu spécifique.
- Un conteneur utilise le noyau de l'hôte Linux, mais voit un espace isolé de processus, réseau, montages, etc. Les namespaces isolent et les cgroups comptabilisent/limitent les ressources ; les effets des limites dépendent de la configuration.

### À toi de prédire

Si deux conteneurs Ubuntu démarrent depuis la même image, et que l'un crée `/tmp/demo`, l'autre voit-il le fichier ? Non : chacun a sa couche d'écriture. Si le premier est arrêté puis redémarré, retrouve-t-il le fichier ? Oui, tant que c'est le même conteneur. S'il est supprimé et recréé : non, sauf si le fichier était dans un montage persistant.

Lire ensuite [Réseau et stockage](network-storage.md), [Dockerfile](dockerfile.md), [Compose](compose.md) et [Administration](administration.md).
