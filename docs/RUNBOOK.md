# Runbook d'incidents : groupe [nom du groupe]

Membres : Hugo Léonardi, Clément Blum, Liam Goutard et Oscar Guérinet

Un runbook est le carnet de bord de l'administrateur : la prochaine personne d'astreinte doit pouvoir résoudre le même problème en lisant votre ligne.

| N° | Exigence | Symptôme observé | Commandes de diagnostic | Cause | Correction (fichier et modification) | Vérification |
|----|----------|------------------|-------------------------|-------|--------------------------------------|--------------|
| 1 | E1 | Le site ne répond pas sur http://localhost:8080. | (on regarde le compose) | On est sur une configuration 8080:8080 alors que l'écoute se fait sur le port 80 | docker-compose.yml, service proxy : 8080:8080 devient 8080:80. | Le site s'affiche ^^ |
| 2 | E2 | 502 Bad Gateway sur /api/health | (on regarde nginx.conf) | nginx envoie sur le port 5000 alors que l'API est sur le 8000 | proxy/nginx.conf : api:5000 devient api:8000 (on aurait pu faire l'inverse avec le compose) | Plus de 502 à cause du port |
| 3 | E2 | Toujours pas de réponse de l'API | (on regarde le Dockerfile) | gunicorn écoute sur 127.0.0.1 donc personne d'autre que lui ne peut le joindre | Dans le Dockerfile on remplace 127.0.0.1:8000 pra 0.0.0.0:8000 | Le proxy arrive à joindre l'API |
| 4 | E2 | L'API plante au démarrage | docker compose logs api (on voit aussi en faisant docker ps que ca ne va pas) | On cherche une base qui s'appelle database alors que le service s'appelle db | Dans docker-compose.yml, DB_HOST: database devient DB_HOST: db | L'API trouve la base |
| 5 | E2 | L'API arrive toujours pas à parler à la base | (on regarde les networks dans le compose) | L'API est sur frontend et la base sur backend, ils se voient pas | docker-compose.yml : on ajoute backend aux réseaux de l'API | L'API et la base sont amis ^^ |
| 6 | E3 | Pas de salles, la table existe pas | (on regarde le init.sql dans le compose) | Le script est monté dans /docker-entrypoint-initdb/ au lieu de /docker-entrypoint-initdb.d/ (sans IA on ne l'aurait pas eu) | docker-compose.yml : on corrige le chemin, puis docker compose down -v (pour reset le contenu de la base)| Les salles s'affichent |
| 7 | E5 | Les réservations disparaissent après un down / up | On regarde le compose (ou docker volume ls) | Pas de volume pour la base donc tout part avec le conteneur | Dans docker-compose.yml on ajoute le volume db-data | La réservation est toujours là après down/up |
| 8 | E6, E8 | L'API démarre plus vite que la base et se fie à sa première tentative donc plante et ne redémarre pas | docker compose down puis docker compose up -d | Pas de healthcheck ou de restart programmé sur la base | Dans docker-compose.yml, healthcheck avec pg_isready sur db avec des paramètres de tentative | db est "healthy" et tout démarre proprement |
| 9 | E7 | L'API et la base repartent pas toutes seules après un crash | docker compose ps | Pas de restart programmé sur l'API et la base | Dans docker-compose.yml,  restart: always sur les trois services (on devrait mettre unless-stopped au cas ou on les forcerait nous meme mais pour l'exo on est sur que les test fonctionnent) | On tue l'API (docker compose exec api sh -c 'kill 1', on met le -c par ce que plus tard on mettra python slim qui ne connait pas "kill". Sinon on fait docker compose exec api kill 1), ca repart |
| 10 | E9 | La base est accessible depuis l'extérieur | docker compose ps | Le port 5432 est publié sur la machine | Dans docker-compose.yml on enlève le ports: 5432:5432 dans db. Il n'y a pas besoin de port puisque les conteneur parlent par l'API | Smoke test E9 OK |
| 11 | E10 | Le mot de passe est dans l'image | docker history --no-trunc sallebook-api:1.0 | Il est écrit en dur dans le Dockerfile avec ENV | Dans  le Dockerfile on enlève la ligne ENV, et on passe DB_PASSWORD: ${POSTGRES_PASSWORD} dans le compose | Plus de mot de passe dans l'image |
| 12 | E11 | L'API tourne en root | docker compose exec api whoami | Aucun utilisateur défini dans le Dockerfile | Dans le Dockerfile on crée appuser et on ajoute USER appuser | whoami répond appuser |
| 13 | E12 | L'image fait 1 Go | docker images ls | L'image python:3.12 standard est trop lourde et Postgre est dans un environnement complet | Dans le Dockerfile on passe sur Pyhton slim et dans le Docker-compose passer postgre en distro alpine pour un environnement plus léger | L'image fait ~200mo |
| 14 | E13 | La base est en postgres:latest | (on regarde le compose) | Avec latest on sait pas quelle version tourne et la version peut changer toute seul a chaque nouveau déploiement | dasn docker-compose.yml, postgres:latest devient postgres:17 | La version reste ficgée |
| 15 | E14 | Pas de limite de RAM sur l'API | docker stats --no-stream | Rien n'est défini dans le compose | docker-compose.yml : on ajoute mem_limit: 256m sur l'API | La limite affiche 256 Mo |

## Fausses pistes

Ce qu'on a cru être un problème, et comment on a vérifié que ce n'en était pas un.

| Ce qu'on soupçonnait | Pourquoi c'était correct |
|----------------------|--------------------------|
| Le mot de passe en clair dans le .env | Normal, le .env reste sur la machine et va pas dans l'image |
| docker kill relance pas les conteneurs malgré restart: always | Docker prend ça pour un arrêt volontaire. Il faut kill le service en executant une commande dans le conteneur lui même |
| Après avoir ajouté le .d au chemin du init.sql, les salles étaient toujours absentes, on a cru que la correction marchait pas et on à grondé Claude | EN fait le chemin était bon, mais PostgreSQL lance le init.sql seulement si la base est vide. Le volume gardait l'ancienne base, il a fallu faire docker compose down -v pour repartir de zéro. On s'excusé au près de Claude. Il l'a bien pris (pouce en l'air) |

## Ce qu'on a appris

- Faut qu'ils soient sur le même réseau sinon ils se voient pas

- Le .env ne suit pas l'image

- Si on corrige tout en même temps ca devient vite le bordel donc fait étape par étape. Une chose à la fois
