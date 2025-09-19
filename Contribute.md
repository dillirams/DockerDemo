- Install nodejs
-Install typescript'
-Install express
-Install prisma
- run npx tsc -init
- mkdir src
-mkdir dist
- npm run build
- npm run start

# DOCKERFILE
install docker
 docker build --network=host -t backend-app .
 create network `docker network create network name`
run postgres image` docker run --name database -e POSTGRES_PASSWORD= your_password -p 5432:5432 postgres`
run backend image`docker run -e DATABASE_URL=postgresql://postgres:dilli03@postgresContainer-1:5432/docker-compose --name compose-app-5 --network compose-network -p 3000:3000 compose-app`
migrate database inside container `docker exec -it compose-app npx prisma migrate dev`



# DOCKER-COMPOSE UP

- Install docker, docker-compose
-RUN `docker-compose up`