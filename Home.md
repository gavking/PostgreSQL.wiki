Welcome to the PostgreSQL wiki!

## Setting up Docker container with PostgreSQL

[PostgreSQL DockerHub Page](https://hub.docker.com/_/postgres/)

`docker run --name some-postgres -e POSTGRES_PASSWORD=mysecretpassword -d postgres` //creates a docker container with postgreSQL database server  

## Setting up PostgreSQL with Data container

* `docker run -v /var_volume1 --name postgres-data postgres`  //create a postgres container that will be the "postgres-data" container  
* `docker run -volumes-from postgres-data --name postgres-client1 postgres`  //create a postgres client and point it at the data container  
* `docker run -volumes-from postgres-data --name postgres-client2 postgres`  //create a second postgres client and point it at the data container for load balancing  