# Administration Docker — Portainer et autres interfaces

## Le modèle mental

Docker CLI, Compose et une interface d'administration parlent au **même moteur Docker**, via son API. Compose décrit un projet ; Portainer peut exploiter et déployer des stacks Compose, mais aussi gérer d'autres ressources et plusieurs environnements.

```text
Terminal / Docker CLI    Compose       Navigateur
         |                  |               |
         |                  |         Portainer Server
         +-------- API Docker -------------+
                       |
                    dockerd
               conteneurs, réseaux, volumes, images
```

Sur un moteur Linux rootful local, l'API est généralement disponible via le socket Unix `/var/run/docker.sock`. Un socket ressemble à un fichier dans l'arborescence, mais sert à communiquer avec un processus : il ne contient pas une copie de la configuration.

## Voir l'API sans installer Portainer

Sur un contexte local de test, avec un utilisateur déjà autorisé à accéder au moteur :

```sh
curl --unix-socket /var/run/docker.sock http://localhost/_ping
curl --unix-socket /var/run/docker.sock http://localhost/containers/json
```

Le premier appel vérifie la disponibilité du moteur ; le second récupère la liste des conteneurs actifs en JSON, équivalent conceptuel de `docker ps`. Ajouter `?all=1` à la deuxième URL pour inclure les conteneurs arrêtés. Le nom localhost dans cette URL est une convention HTTP : curl passe par le socket Unix, pas par un port réseau. Ne pas partager les métadonnées sensibles reçues.

### Ce qu'apporte l'interface

| Dans une UI d'administration | Opération Docker comparable |
|---|---|
| Conteneurs : liste, état | `docker ps -a` |
| Start / Stop / Restart | `docker start/stop/restart NOM` |
| Logs, inspection, statistiques | `docker logs`, `docker inspect`, `docker stats` |
| Console | `docker exec -it NOM sh` |
| Images et registres | `docker images`, `docker pull` |
| Réseaux et volumes | `docker network ls`, `docker volume ls` |
| Stacks | Déploiement d'une définition Compose |
| Environnements | Plusieurs moteurs gérés centralement |

Portainer propose aussi de déployer à partir d'un fichier Compose importé ou d'un dépôt Git, d'organiser plusieurs environnements, et de gérer des habilitations. Les options de redeploiement automatique, les permissions granulaires (RBAC en Business Edition) et autres fonctions avancées varient selon l'édition et le type d'environnement.

### Comment le conteneur Portainer peut-il contrôler Docker ?

Voici le **principe** de sa configuration Compose sur un moteur de test prenant en charge le socket local (exemple illustratif, pas une procédure universelle, ne pas déployer sur un hôte partagé) :

```yaml
services:
  portainer:
    image: portainer/portainer-ce:lts
    ports:
      - "127.0.0.1:9443:9443"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - portainer-data:/data
volumes:
  portainer-data:
```

- Le premier montage permet au service de parler au moteur Docker de l'hôte.
- Le second protège les données propres à l'outil lors d'une recréation de son conteneur.
- Le port HTTPS est publié sur la boucle locale uniquement (Portainer génère généralement un certificat autosigné lors de l'installation).
- Le service ne crée pas un second moteur Docker.

!!! danger "Le socket Docker est un accès d'administration"
    Un processus qui peut utiliser ce socket peut généralement contrôler les conteneurs et obtenir un contrôle de niveau root sur l'hôte rootful. Le monter en mode `:ro` ne transforme pas l'API Docker en API en lecture seule. Ne pas exposer l'API sans authentification ni donner le socket à des applications non maîtrisées. Ne pas désactiver SELinux ou utiliser un conteneur privilégié simplement pour contourner un problème de permissions. La procédure Portainer officielle impose des conditions particulières sur SELinux ; préférer une VM de test dédiée compatible avant installation et suivre les exigences de la version.

## Exploitation centralisée

Un serveur Portainer peut gérer une infrastructure locale ou distantes via des agents ou des connexions à l'API selon le mode de déploiement. Il ne faut pas confondre cette couche de gestion avec le moteur, ni avec un orchestrateur distribué.

Conseil : faire de Git et des fichiers Compose la source de vérité. Les actions manuelles dans l'interface sont utiles pour diagnostiquer ou intervenir, mais les changements durables doivent être reportés dans la configuration versionnée et déployés de manière contrôlée. Une UI n'élimine ni le besoin de sauvegardes ni celui de comprendre les montages, ports, permissions et réseaux.

[Documentation Portainer : installation Linux](https://docs.portainer.io/start/install-ce/server/docker/linux) · [Stacks](https://docs.portainer.io/user/docker/stacks/add) · [Environnements](https://docs.portainer.io/admin/environments/add) · [Habilitations](https://docs.portainer.io/admin/user/roles) · [Sécurité Docker](https://docs.docker.com/engine/security/)
