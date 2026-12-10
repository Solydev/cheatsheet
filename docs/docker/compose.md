# Docker Compose

Compose décrit plusieurs services dans un fichier YAML. Sur une installation moderne, la commande est `docker compose` (plugin Compose).

Exemple local : un serveur web et un service Redis, sans publication du port Redis vers l'hôte.

```yaml
services:
  web:
    image: nginx:alpine
    ports:
      - "127.0.0.1:8080:80"
  cache:
    image: redis:alpine
    volumes:
      - cache-data:/data
volumes:
  cache-data:
```

Les services rejoignent par défaut le réseau du projet et peuvent se joindre par leur nom de service. Cet exemple illustre la configuration ; Nginx n'est pas ici configuré pour utiliser Redis.

```sh
docker compose version
docker compose config
docker compose up -d
docker compose ps
docker compose logs -f --tail 100
docker compose exec cache redis-cli ping
docker compose down
```

Utiliser un répertoire de test distinct et un port libre. `down` conserve normalement les volumes nommés ; `down -v` supprime les volumes du projet non externes. `depends_on` impose un ordre de démarrage, pas la disponibilité applicative sans condition de santé adaptée.

Les variables interpolées depuis le shell ou un fichier .env ne sont pas toutes injectées automatiquement dans les conteneurs : distinguer interpolation, environment et env_file. Ne jamais committer de secrets.

[Documentation Compose](https://docs.docker.com/compose/)
