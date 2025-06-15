
## Task 1 – Introduction to Docker CLI 

2. Run Your First Container
```
docker run hello-world
```

![image](https://github.com/user-attachments/assets/77527bbc-03bc-487e-ae79-b70e1c016fee)


3. List Containers and Images

    - List running containers:
       ```
       docker ps
       ```
    - List all containers (including stopped)
       ```
       docker ps -a
       ```
    - List downloaded images
       ```
       docker images
       ```
![image](https://github.com/user-attachments/assets/e1786d1f-73da-4e10-b726-52d3baddb9b5)


4. Stop and Remove Containers

    - Stop a running container:
       ```
       docker stop <container_id>
       ```
    - Remove a stopped container:
       ```
       docker rm <container_id>
       ```
    - Remove all stopped containers:
       ```
       docker container prune
       ```

![image](https://github.com/user-attachments/assets/671f5b68-0025-493d-b24e-aa5024bfa818)


5. Remove Docker Images

    - Remove a specific image:
       ```
       docker rmi <image_id>
       ```
    - Remove all unused images:
       ```
       docker image prune
       ```

![image](https://github.com/user-attachments/assets/53296c26-0007-4369-a6e2-a85a18094b23)

---------------------------------------------------------------------------------------

## Task 2 – Working with Docker Images

1. Pull the nginx Image

```
docker pull nginx
```

![image](https://github.com/user-attachments/assets/ef4be050-e13b-4239-af05-ad2dea33b68e)

![image](https://github.com/user-attachments/assets/6cd373d3-d7f9-40dd-98f1-b031263dde44)


2. Run the Web Server

```
docker run -d -p 8080:80 --name my-nginx nginx
```
Explanation:
* -d: Run in detached mode (in the background)

* -p 8080:80: Map port 8080 on your machine (host) to port 80 inside the container (where nginx listens)

* --name my-nginx: Assigns a name to the container

![image](https://github.com/user-attachments/assets/f8808880-cf9a-4b17-8dde-245aeb12c1bd)

![image](https://github.com/user-attachments/assets/6d9d849e-7dfc-4a8e-899e-36cf4210fe22)


3. Verify the Web Server is Running

```
curl http://localhost:8080
```
![image](https://github.com/user-attachments/assets/67cfdf50-b5f7-4bca-aa41-bb073201fbad)

![image](https://github.com/user-attachments/assets/e892cae5-6792-485c-b261-cc1d426b46e9)


4. Use a Lightweight Image

```
docker pull nginx:alpine
docker run -d -p 8081:80 --name my-nginx-alpine nginx:alpine
```
![image](https://github.com/user-attachments/assets/109ff8d1-a712-4f47-8bee-0f5c16fa0c9a)


Now verify it via:

```
curl http://localhost:8081
```

![image](https://github.com/user-attachments/assets/05a37c9b-41f5-47b4-a9bf-bd2bc9f80805)


5. Compare Image Sizes

```
docker image ls
```

![image](https://github.com/user-attachments/assets/b4e3de3f-154a-4ab7-af35-6cd07dfacc20)

The alpine version is significantly smaller and ideal for production environments

6. Cleanup

```
docker stop my-nginx my-nginx-alpine
docker rm my-nginx my-nginx-alpine
```

![image](https://github.com/user-attachments/assets/f84c9730-d392-4c9d-8acc-2a413b4b98db)


```
docker rmi nginx nginx:alpine
```
![image](https://github.com/user-attachments/assets/c71ac58f-fdb1-486f-83fb-ccd42f5203aa)

---------------------------------------------------------------------------------------

## Task 3 – Dockerfile Basics

1. Build from Dockerfile


    ```
    index.js:

    import express from 'express';
    import dotenv from 'dotenv';

    app.get('/', (req, res) => {
      res.send('Hello from Docker\n');
    });

    app.listen(port, () => {
      console.log(`App is running at http://localhost:${port}`);
    });
    ```

    ```
    Dockerfile:

    FROM node:18-alpine

    WORKDIR /app

    COPY package*.json ./

    RUN apk add --no-cache curl && rm -rf /var/cache/apk/*

    RUN npm install

    COPY . .

    EXPOSE 3000

    HEALTHCHECK --interval=30s --timeout=5s --start-period=5s --retries=3 CMD curl -f http://localhost:3000/ || exit 1

    CMD ["npm", "start"]
    ```

```
docker build -t hello-from-dockerfile .
```
![image](https://github.com/user-attachments/assets/a482fb16-bb44-41c4-979a-54645226318e)

2. Run Your Custom App

```
docker run -d -p 3000:3000 --name docker_project hello-from-dockerfile
```
![image](https://github.com/user-attachments/assets/f9cb2fbd-fa08-471e-9048-1c1563cad16a)


```
curl http://localhost:3000
```
![image](https://github.com/user-attachments/assets/23f7efa9-35f3-4674-aa32-b416d6d7c74f)


3. Explore Inside Container

```
docker exec -it docker_project bash
ls -la
exit
docker image ls
```

4. Use .dockerignore to Optimize Image Size

before .dockerignore:

![image](https://github.com/user-attachments/assets/378c15d4-aa75-4075-a8b5-495101be4d01)

after .dockerignore:

![image](https://github.com/user-attachments/assets/101b6187-be1c-409b-879f-7f8d35936b77)

---------------------------------------------------------------------------------------

## Task 4 – Custom Networking and Multi-container Setup 

1. Build App

    ```
    update index.js:

    import express from 'express';
    import dotenv from 'dotenv';
    import mongoose from 'mongoose';

    const host = process.env.MONGO_HOST;
    const username = process.env.MONGO_INITDB_ROOT_USERNAME;
    const password = process.env.MONGO_INITDB_ROOT_PASSWORD;
    const uri = `mongodb://${username}:${password}@${host}:27017/?authSource=admin`;

    mongoose.connect(uri)
     .then(() => console.log('Connected to MongoDB via Mongoose'))
     .catch(err => console.error('Connection failed:', err));

    app.get('/', (req, res) => {
      res.send('Hello from Docker + Mongoose\n');
    });

    app.listen(port, () => {
      console.log(`App is running at http://localhost:${port}`);
    });
    ```

```
docker build -t docker-webapp .
```
![image](https://github.com/user-attachments/assets/3c1e1ae8-548b-48e0-8894-bc7f520cae23)

2. Create Custom Network

```
docker network create mynet
```
![image](https://github.com/user-attachments/assets/b3fef14e-bffc-4ed4-83f5-26730291f9b3)

```
docker network ls
```
![image](https://github.com/user-attachments/assets/7585ef31-f84e-4b21-8d13-cef4150178d6)

3. Run MongoDB in the Network

```
docker run -d --name mongodb --network mynet -e MONGO_USERNAME=admin -e MONGO_PASSWORD=1234 mongo
```
![image](https://github.com/user-attachments/assets/29c6805a-bcbf-47d5-bc01-bb2a47842aba)

4. Access MongoDB CLI

```
docker exec -it mongodb mongosh -u admin -p 1234 --authenticationDatabase admin
use admin
db.system.users.find().pretty()
```
![image](https://github.com/user-attachments/assets/7d0796b7-b801-42c4-b5c0-edfa1e51d6e9)


5. Run Your Web App in the Network

```
docker run -d --name webapp --network mynet --env-file .env -p 3000:3000 docker-webapp
```
![image](https://github.com/user-attachments/assets/80aaf7ae-b980-4874-bf06-4867048e67c5)

```
docker network inspect mynet
```
![image](https://github.com/user-attachments/assets/62aee4be-4041-4f08-ae42-e1879c964daa)

```
docker logs webapp
```
![image](https://github.com/user-attachments/assets/32050bf0-5fca-404d-8abf-007dbd71e8ae)

6. Network Diagnostics

```
docker exec -it webapp bash
apt update && apt install -y iputils-ping
ping mongodb
```
![image](https://github.com/user-attachments/assets/0627a6a4-bbdf-4195-874f-3a6355587072)

---------------------------------------------------------------------------------------

## Task 5 – Docker Compose Intro 

1. Compose Up

    ```
    docker-compose.yml:

    version: '3.8'

    services:
      mongodb:
        image: mongo:8.0.10
        container_name: mongodb
        restart: always
        env_file: 
          - .env
        environment:
        MONGO_INITDB_ROOT_USERNAME: ${MONGO_INITDB_ROOT_USERNAME}
        MONGO_INITDB_ROOT_PASSWORD: ${MONGO_INITDB_ROOT_PASSWORD}
        volumes:
          - mongo-data:/data/db
        networks:
          - mynet

      webapp:
        build:
          context: .
        dockerfile: Dockerfile
        image: myapp:1.0.0
        container_name: webapp
        restart: always
        env_file:
          - .env
        environment:
          PORT: ${PORT}
          MONGO_HOST: mongodb
        ports:
          - "3000:3000"
        depends_on:
          - mongodb
        networks:
          - mynet

    volumes:
      mongo-data:

    networks:
      mynet:
        driver: bridge
    ```

```
docker-compose up -d --build
```
![image](https://github.com/user-attachments/assets/569dee4e-b24b-4cfd-8bc0-c0d161d082fa)

2. Check Everything

```
docker images
docker ps
docker volume ls
```
![image](https://github.com/user-attachments/assets/0894cb8c-573f-4fcd-ac88-c5889b9d1988)

```
curl http://localhost:3000
docker network ls
```
![image](https://github.com/user-attachments/assets/da79c86e-c621-4d80-8116-2f12c2096a67)

```
docker network inspect 16eebe505976
```
![image](https://github.com/user-attachments/assets/59c82b9e-cc95-4f25-a96c-20c407c31f56)

3. Test Inter-Container Communication

```
docker exec -it webapp bash
apt update && apt install -y iputils-ping
ping mongodb
CTRL + C
exit
```
![image](https://github.com/user-attachments/assets/210371b6-7b4c-456e-ab72-007f3880a4d9)

```
docker logs webapp
```
![image](https://github.com/user-attachments/assets/7e278d53-7d6d-4fba-b52e-db62c9f41e57)



## Task 6 – Monitoring & Logging Basics

1. Logs and Inspection

```
docker logs webapp
```
![image](https://github.com/user-attachments/assets/d386b9c0-b788-4065-a95d-e8b45bc1b5cf)

```
docker inspect webapp | grep -A 20 "Health"
```
![image](https://github.com/user-attachments/assets/3a5cfab0-c758-48ec-9a25-cf65cd991583)


## Task 7 – Advanced Docker Features

1. Tag and Push to DockerHub

```
docker tag myapp:1.0.0 your_dockerhub_username/myapp:1.0.0
```
![image](https://github.com/user-attachments/assets/530fd1c2-b91e-4566-bbac-a61630651db7)

```
docker push your_dockerhub_username/myapp:1.0.0
```
![image](https://github.com/user-attachments/assets/bdcd1231-4138-44a7-a160-b1d7a6191435)


![image](https://github.com/user-attachments/assets/65720920-7a40-490a-b0e7-5b9241495fa2)


2 created action

https://github.com/snir1551/DevOps-Linux/blob/main/.github/workflows/docker.yml



## The final solution:

https://github.com/snir1551/DevOps-Linux/tree/main/week6_practice
