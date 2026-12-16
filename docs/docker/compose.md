# Docker Compose — déployer une application complète

## Modèle mental

Un Dockerfile décrit **comment construire une image**. Un fichier Compose décrit **comment exécuter une application** : images ou builds, services, ports, variables, montages et réseaux.

Sans Compose, on lance plusieurs commandes `docker run` et on crée leur réseau à la main. Avec Compose, on versionne l'intention dans `compose.yaml`, puis on demande à Compose de l'appliquer. Compose appelle le même moteur Docker que la CLI.

Un service est une définition logique ; un conteneur est une instance de ce service. Par défaut, Compose nomme les ressources en fonction du projet (souvent le nom du dossier). Préférer le nom du service pour les communications, pas l'IP ou le nom généré du conteneur.

## Lab progressif : serveur web + client

Dans un dossier de formation neuf, sans données utiles, créer :

```sh
mkdir -p website
echo '<h1>Bonjour Docker</h1>' > website/index.html
```

Créer `compose.yaml` (le port 8081 doit être libre) :

```yaml
services:
  web:
    image: nginx:alpine
    ports:
      - "127.0.0.1:8081:80"
    volumes:
      - ./website:/usr/share/nginx/html:ro
  client:
    image: alpine
    command: sleep infinity
```

Sur un hôte avec SELinux en mode enforcing, un bind mount dédié au lab peut nécessiter `:ro,Z` plutôt que `:ro` (relabel privé). Ne jamais relabelliser indistinctement un répertoire système ou partagé pour contourner un refus.

### Traduction de Compose en Docker CLI

| YAML | Équivalent conceptuel |
|---|---|
| `image: nginx:alpine` | Image fournie à `docker run` |
| `ports: ["127.0.0.1:8081:80"]` | `-p 127.0.0.1:8081:80` |
| `volumes: [./website:/usr/share/nginx/html:ro]` | `-v "$(pwd)/website:/usr/share/nginx/html:ro"` |
| `command: sleep infinity` | Commande fournie après le nom de l'image |
| `environment:` | `-e NOM=valeur` |
| `build: .` | Construction depuis le Dockerfile, puis utilisation de l'image |

Les deux premières colonnes ne sont pas un script à exécuter en plus de Compose : elles servent à comprendre ce que Compose orchestre.

```sh
docker compose version
docker compose config        # vérifier le modèle résolu
docker compose up -d         # créer ou actualiser et démarrer
docker compose ps -a         # vérifier l'état, y compris les conteneurs arrêtés
curl http://127.0.0.1:8081/
docker compose exec client wget -qO- http://web/
```

Les deux requêtes doivent afficher le même HTML. Modifier le fichier hôte et réinterroger : aucune reconstruction ni redémarrage nécessaire, car le bind mount donne accès au fichier de l'hôte.

### Réseau : ne pas confondre port publié et port interne

```text
Hôte 127.0.0.1:8081 -----> web:80
                             ^
                             |
client ----------------------+
       réseau Compose partagé
```

Compose crée par défaut un réseau bridge pour le projet et inscrit le nom des services dans son DNS. Le client contacte donc `web:80`, **pas** `localhost:8081`. Supprimer la section `ports` du service web puis réappliquer `up -d` : l'appel depuis le client fonctionne toujours ; l'accès via le port 8081 de l'hôte ne fonctionne plus, sauf si un autre processus écoute à ce port. Si une DB n'est utilisée que par une application sur son réseau, il est généralement inutile de publier son port.

## Livrer le site dans une image (Dockerfile)

Remplacer le service web par :

```yaml
  web:
    build: .
```

Garder le client. Créer un `Dockerfile` dans le dossier du projet :

```dockerfile
FROM nginx:alpine
COPY website/ /usr/share/nginx/html/
```

```sh
docker compose up -d --build web
docker compose exec client wget -qO- http://web
```

Modifier le HTML sur l'hôte puis refaire la requête : la modification n'apparaît pas. Pourquoi ? Le fichier a été **copié dans l'image au build**, contrairement au bind mount. Un restart redémarre la même instance ; `up -d --build web` reconstruit l'image et recrée le conteneur si nécessaire. Regarder les étapes de build : Docker réutilise celles encore valides. Dans un projet réel, utiliser `.dockerignore` pour ne pas envoyer des données inutiles ou sensibles au contexte.

## Persistance : volume nommé

Ajouter au service client, sous `command` :

```yaml
    volumes:
      - data:/data
```

Puis déclarer à la racine du YAML (au même niveau que `services`) :

```yaml
volumes:
  data:
```

```sh
docker compose up -d
docker compose exec client touch /data/durable.txt /tmp/local.txt
docker compose down
docker compose up -d
docker compose exec client ls /data/durable.txt
docker compose exec client ls /tmp/local.txt
```

Le premier fichier survit, le second non : la couche inscriptible du conteneur est supprimée avec lui. `down` conserve les volumes nommés ; `down -v` supprime aussi les volumes déclarés non externes et les volumes anonymes attachés. **Ne pas utiliser cette dernière option sur des données utiles.** Un volume n'est pas une sauvegarde.

## Paramétrer DEV, QA, PROD : .env

Exemple de fichier `.env` :

```dotenv
WEB_PORT=8081
```

Ajouter au service web :

```yaml
    ports:
      - "127.0.0.1:${WEB_PORT}:80"
```

Vérifier avec `docker compose config`, puis appliquer avec `up -d`. Le fichier `.env` fournit les valeurs utilisées lors de l'interpolation du YAML ; il ne transmet pas automatiquement ces valeurs aux conteneurs.

Pour transmettre une variable d'environnement au processus d'un conteneur, déclarer par exemple :

```yaml
    environment:
      APP_MODE: "dev"
```

Ou utiliser `env_file: ./app.env`. Attention à la priorité entre sources et aux secrets : éviter les secrets dans Git, dans des images et dans les sorties de `config` partagées.

## Les commandes à choisir selon le besoin

| Besoin | Commande | Effet important |
|---|---|---|
| Vérifier le fichier | `docker compose config` | Résout l'interpolation et valide le modèle |
| Déployer / appliquer une modification | `docker compose up -d` | Crée ou recrée les services concernés |
| Construire puis déployer | `docker compose up -d --build` | Build + réconciliation |
| Récupérer de nouvelles images | `docker compose pull` | Télécharger ; ne redéploie pas à lui seul |
| État | `docker compose ps -a` | Distingue Created, Running, Exited |
| Journaux | `docker compose logs -f --tail 100 web` | Suivre les logs du service web |
| Shell | `docker compose exec client sh` | Dans le conteneur existant ; pas forcément bash |
| Arrêter / relancer | `docker compose stop` / `docker compose start` | Garder les conteneurs |
| Redémarrer | `docker compose restart web` | Pas de nouvelle configuration ni de nouvelle image |
| Retirer le projet | `docker compose down` | Conteneurs/réseaux supprimés, volumes nommés conservés |
| Effacer les données du lab | `docker compose down -v` | Destructif : vérification et sauvegarde avant usage |

### Dépendances

`depends_on` peut organiser le démarrage des services. L'ordre de démarrage n'est pas une preuve que l'application dépendante est prête. Utiliser un healthcheck approprié, une condition de santé si nécessaire et des mécanismes de retry côté application. Exemple : un service Redis peut être vérifié avec `redis-cli ping` ; Nginx n'utilise pas Redis sans configuration applicative.

## Diagnostic : le site répond, mais ce n'est pas le bon !

1. `docker compose ps -a` : si le conteneur est seulement Created, ne pas supposer qu'il a démarré.
2. `ss -ltnp 'sport = :8081'` : qui écoute déjà sur le port de l'hôte ?
3. Chercher le message d'erreur d'`up` ; ne pas tuer le processus existant.
4. Si nécessaire, changer **le port hôte** dans Compose, pas le port interne, puis relancer `up -d` et retester.
5. Contrôler ensuite les logs, le réseau et les montages si nécessaire.

Ces labs sont des exemples pédagogiques à exécuter sur un environnement de test ; adapter ports, chemins, permissions et versions. Les tags d'images employés sont mutables.

[Documentation Compose](https://docs.docker.com/compose/) · [Réseaux Compose](https://docs.docker.com/compose/how-tos/networking/) · [Variables](https://docs.docker.com/compose/how-tos/environment-variables/variable-interpolation/) · [Administration Docker](administration.md)
