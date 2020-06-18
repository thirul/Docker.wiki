Welcome to the Docker wiki!


*docker rm -vf $(docker ps -a -q)

Docker | Action | Command
--- | --- | ---
Images | remove all  | **docker rmi -f $(docker images -a -q)**
Images | remove | **docker rmi image_name**
Images | show list  | **docker images**
--- | --- | ---
Containers| remove all with volumes  | **docker rm -vf $(docker ps -a -q)**
Containers| remove | **docker rm container_name**
Containers| show list (up)  | **docker ps**
Containers| show list all  | **docker ps -a**