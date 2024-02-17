

## Docker Cheatsheet

### Commandes de base

- **`docker run hello-world`**  
  Lance un conteneur Docker utilisant l'image `hello-world`, utile pour vérifier que Docker est correctement installé et fonctionnel.

- **`docker run -it ubuntu bash`**  
  Exécute un conteneur Docker en mode interactif (`-it`) utilisant l'image `ubuntu` et ouvre un shell bash dans ce conteneur. Cela permet d'explorer l'environnement Ubuntu dans le conteneur.

- **`docker inspect [OPTIONS] NAME|ID [NAME|ID...]`**  
  Affiche des informations détaillées sur un ou plusieurs conteneurs, images, volumes, ou réseaux. Les informations incluent l'ID, la configuration, le réseau, etc.

- **`docker ps [OPTIONS]`**  
  Liste tous les conteneurs Docker en cours d'exécution. Les options permettent de modifier le format d'affichage ou d'inclure les conteneurs arrêtés.

- **`network ps/create`**  
  `docker network ls` liste tous les réseaux Docker.  
  `docker network create [OPTIONS] NETWORK` crée un nouveau réseau Docker. Permet de connecter plusieurs conteneurs entre eux de manière isolée.

- **`docker container ls -a`**  
  Liste tous les conteneurs Docker, y compris ceux qui sont arrêtés. L'option `-a` inclut les conteneurs inactifs dans la liste.

- **`docker image ls`**  
  Affiche toutes les images Docker disponibles localement. Equivalent à `docker images`.

- **`docker images`**  
  Identique à `docker image ls`, liste toutes les images Docker disponibles localement.

- **`docker run --name=mon-serveur-web nginx`**  
  Lance un conteneur Docker nommé `mon-serveur-web` utilisant l'image `nginx`. Utile pour démarrer un serveur web rapidement.

- **`docker run -p80:80 --name mon-serveur-web nginx`**  
  Lance un conteneur Docker nommé `mon-serveur-web` utilisant l'image `nginx` et mappe le port 80 du conteneur au port 80 de l'hôte, permettant ainsi d'accéder au serveur web depuis l'hôte.

- **`docker exec -it [CONTAINER] /bin/bash`**  
  Ouvre un shell bash dans un conteneur Docker spécifié, en mode interactif. Permet d'exécuter des commandes à l'intérieur du conteneur.

### Gestion des paquets dans le conteneur

- **`apt update` / `apt install [PACKAGE]`**  
  Met à jour la liste des paquets disponibles et installe des paquets dans un conteneur Docker basé sur Debian ou Ubuntu. Utilisé souvent après avoir accédé au conteneur via `docker exec`.

### Manipulation de fichiers et dossiers

- **`/usr/share/nginx/html/index.html`**  
  Chemin vers le fichier `index.html` par défaut pour un serveur web Nginx dans un conteneur Docker. Utile pour personnaliser la page d'accueil du serveur web.

### Sauvegarde et restauration de conteneurs

- **`docker container commit [CONTAINER] [REPOSITORY[:TAG]]`**  
  Crée une nouvelle image à partir d'un conteneur modifié. Permet de sauvegarder l'état d'un conteneur pour le réutiliser ultérieurement ou le partager.

## Labo 2

### Bind Mount
La commande 
```
docker run  -p 80:80 \
          --name web \ 
          --mount type=bind,source="$(pwd)"/html,target=/usr/share/nginx/html/ \ 
          custom-nginx
```
est une commande linux, voilà la version windows : 

```
docker run -p 80:80 --name web --mount type=bind,source="C:/Users/legra/Documents/Q2BAC2/Admin 2/TP1/html",target=/usr/share/nginx/html/ custom-nginx
```

Stopper et supprimer le container : 
```
docker stop web
docker rm web
```

### Volume
Linux : 
```
docker run  -p 80:80 \
			--name web-volume \
			--mount source=mon-volume,target=/usr/share/nginx/html/ \
			custom-nginx
```

Windows: 
```
docker run -p 80:80 --name web-volume --mount source=mon-volume,target=/usr/share/nginx/html/ custom-nginx
```

- docker volume inspect web-volume

- docker volume create <nom du container>
```
docker run -p 81:80 --name web-volume-2 --mount source=mon-volume,target=/usr/share/nginx/html/ nginx
```

### Réseau docker

- `docker run --net=my-net --name=web-my-net custom-nginx`
- `docker network create --subnet=10.10.10.0/24 custom-network`

### docker compose
- `docker-compose up`
```
version: "3"
name: tp2
services:
  web1:
    image: custom-nginx  
    ports:
      - 80:80    
    networks:
      - my-net  
    volumes: 
      - web-volume:/usr/share/nginx/html/
  web2: 
    image: custom-nginx
    ports:
      - 81:80
    volumes:
      - web-volume:/usr/share/nginx/html/
    networks:
      - my-net
volumes:
  web-volume:

networks:
  my-net: 
    driver: bridge 
    ipam: 
      config: 
        - subnet: 10.0.1.0/24
```
