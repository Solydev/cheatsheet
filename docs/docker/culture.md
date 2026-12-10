# Docker Culture

Comprendre pourquoi la conteneurisation existe, comment elle fonctionne et comment elle a changé la livraison logicielle.

## Playlist vidéo — dans l'ordre

1. [Docker in 100 Seconds — Fireship (2020)](https://www.youtube.com/watch?v=Gjnup-PuquQ) : aperçu des grands concepts (EN).
2. [The Future of Linux Containers — Solomon Hykes, PyCon 2013](https://www.youtube.com/watch?v=wW9CAH9nSLs) : présentation publique historique de Docker (EN). [Archive PyVideo](https://pyvideo.org/pycon-us-2013/the-future-of-linux-containers.html).
3. [Containers From Scratch — Liz Rice, GOTO 2018](https://www.youtube.com/watch?v=8fi7uSYlOdc) : comprendre les namespaces, les cgroups et l'isolation en construisant un conteneur (EN). [Page de la conférence](https://gotopia.tech/sessions/429/containers-from-scratch).

[Ouvrir les trois vidéos dans une file YouTube](https://www.youtube.com/watch_videos?video_ids=Gjnup-PuquQ,wW9CAH9nSLs,8fi7uSYlOdc) (si le lecteur accepte ce lien ; les liens individuels restent disponibles).

Les vidéos historiques expliquent les mécanismes et le contexte, pas la syntaxe actuelle. Ne pas exécuter les manipulations bas niveau sur une machine de production.

## Articles et lectures

| Ressource | Pourquoi la lire |
|---|---|
| [How Containers Work — Julia Evans](https://jvns.ca/blog/2020/04/27/new-zine-how-containers-work/) | Article de présentation et extraits d'un zine sur le noyau Linux ; le zine complet est vendu séparément. |
| [About the Open Container Initiative](https://opencontainers.org/about/overview/) | Comprendre les standards ouverts : images, runtime, distribution. |
| [Building best practices — Docker](https://docs.docker.com/build/building/best-practices/) | Relier la construction d'images aux pratiques de production. |
| [Docker Learn : containers](https://docs.docker.com/learn/paths/get-started-with-docker-containers/) | Parcours pratique officiel. |
| [Lab : Getting Started with Docker](https://docs.docker.com/guides/lab-container-getting-started/) | Exercices guidés officiels. |

## Repères

Docker est présenté publiquement en 2013 ; l'OCI est créée en 2015 pour promouvoir des standards communs. Docker n'a pas inventé les mécanismes d'isolation Linux : il les a rendus plus accessibles dans un workflow de construction, distribution et exécution d'applications.

Question à méditer : pourquoi une image OCI peut-elle être exécutée par plusieurs outils, et en quoi cela est-il différent de Docker Engine ?

Sélection éditoriale initiale ; enrichissement au fil des découvertes. Les liens pointent vers les sources originales.
