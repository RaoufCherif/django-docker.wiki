# Les etapes pour créer un docker container.

### Lister tous les images 
`docker images`
### Créer une image avec un nom d'image 
 `docker build -t new-image-raouf` 
### Créer un contnair et avoir la main pour taper des commandes
`docker run -it new-image-raouf  bash`
### Delete des image docker rmi id de l'image
`docker rmi 65664aca8422 38f843f09b38`
### Renomer une image
`docker tag 21c65cf41b8d raouf`

```
docker ps 
docker ps -a
docker ps -aq
docker rm -f $(docker ps -aq)
```






    