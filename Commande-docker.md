# Les etapes pour créer un docker container.

### Lister tous les images 
`docker images`
### Créer une image avec un nom d'image 
 `docker build -t new-image-raouf .` 
### Créer un contnair et avoir la main pour taper des commandes
`docker run -it new-image-raouf  bash`
### Delete des image docker rmi id de l'image
`docker rmi 65664aca8422 38f843f09b38`
### Renomer une image
`docker tag 21c65cf41b8d raouf`

### Lister tous les images 
`docker ps` 
### Lister les tous les images
`docker ps -a`
### Lister les tous Ids des images  
`ocker ps -aq`
### Force Delete tous les images   
`docker rm -f $(docker ps -aq)`
### Entrer dans un existant container
`docker exec -it ac348d274c41 bash`
### changer docker-compose pour docker compose
`docker compose' + 'argument'







    