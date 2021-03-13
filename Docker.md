```

docker run -d -p 80:80 docker/getting-started
where:
-d - run the container in detached mode (in the background)
-p 80:80 - map port 80 of the host to port 80 in the container
docker/getting-started - the image to use

docker run -it centos bash //it przełącza na opdalany kontener
exit //wychodzi z kontenera

docker pull nazwa //tylko ściąga, nie uruchamia

docker ps //dziłające kontenery
docker ps -a //wszytkie kontenery

docker stop nazwaKontenera_lubId  //zatrzymuje kontener
docker rm nazwaLubId //usuwa kontener

docker images //lista images
docker rmi nazwaImaga //usuwa obraz, trzeba się upewnić, źe nic go nie używa

docker exec nazwaLubId cat /etc/hosts //uruchamia komendę na działającym kontenerze
docker attach

```