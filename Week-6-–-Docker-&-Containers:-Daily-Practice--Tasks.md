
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

```
docker build -t hello-from-dockerfile .
```
![image](https://github.com/user-attachments/assets/a482fb16-bb44-41c4-979a-54645226318e)


```
docker run -d -p 3000:3000 --name docker_project hello-from-dockerfile
```
![image](https://github.com/user-attachments/assets/f9cb2fbd-fa08-471e-9048-1c1563cad16a)


```
curl http://localhost:3000
```
![image](https://github.com/user-attachments/assets/23f7efa9-35f3-4674-aa32-b416d6d7c74f)




```
docker exec -it docker_project bash
ls -la
exit
docker image ls
```

before .dockerignore:

![image](https://github.com/user-attachments/assets/378c15d4-aa75-4075-a8b5-495101be4d01)

after .dockerignore:

![image](https://github.com/user-attachments/assets/101b6187-be1c-409b-879f-7f8d35936b77)

---------------------------------------------------------------------------------------

## Task 4 – Custom Networking and Multi-container Setup 

```
docker network create mynet
```