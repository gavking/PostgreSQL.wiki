## Setting up a simple Docker container with PostgreSQL

Further information on the official PostgreSQL docker image can be found here:

[PostgreSQL DockerHub Page](https://hub.docker.com/_/postgres/)

`docker run --name some-postgres -e POSTGRES_PASSWORD=mysecretpassword -d postgres` //creates a docker container with postgreSQL database server  

## Setting up PostgreSQL with separate container for data

Create a container called postgres-data that will be hold the database. Run additional containers (postgres-client1 and postgres-client2)that act as clients to the data container. Set these to use the volume (/var_volume1) from the postgres-data container. Use the same base image, postgres, for all the containers.

* `docker run -v /var_volume1 --name postgres-data postgres`  //create a postgres container that will be the "postgres-data" container  
* `docker run -volumes-from postgres-data --name postgres-client1 postgres`  //create a postgres client and point it at the data container  
* `docker run -volumes-from postgres-data --name postgres-client2 postgres`  //create a second postgres client and point it at the data container for load balancing  