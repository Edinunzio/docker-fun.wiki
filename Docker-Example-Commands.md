# Commands used in demo
**Make sure docker is installed before going any further**

`docker run hello-world` 

<img width="619" alt="Screen Shot 2022-08-11 at 4 06 47 PM" src="https://user-images.githubusercontent.com/652627/184231719-cc49d3d4-85a6-46a2-be56-89e16e415c2b.png">


What containers are currently running? 
`docker ps` 

<img width="619" alt="Screen Shot 2022-08-11 at 4 08 46 PM" src="https://user-images.githubusercontent.com/652627/184232511-3e75f9e4-c892-4f6d-9cc7-0571203d7128.png">


What are all the containers on my machine, including ones that have been stopped? 
`docker ps -a` 

<img width="624" alt="Screen Shot 2022-08-11 at 4 09 36 PM" src="https://user-images.githubusercontent.com/652627/184232841-80eb7f4d-7919-4277-8352-985b929de845.png">

How to remove a container
`docker rm <container id>` 

<img width="622" alt="Screen Shot 2022-08-11 at 4 11 48 PM" src="https://user-images.githubusercontent.com/652627/184233570-8f6af9e8-02ea-4faa-9fa4-8f14175a03de.png"> 

It is a good idea to re-run `docker ps -a` to confirm that the container has indeed been removed.


Pulling and running an ubuntu image with a bash shell:
`docker run -it ubuntu bash` 

<img width="585" alt="Screen Shot 2022-08-11 at 4 13 16 PM" src="https://user-images.githubusercontent.com/652627/184233793-1ef0494d-03c9-4b58-8b29-426be1122050.png"> 

First docker looks for the image locally, since it can’t find it, it then goes to docker hub to look for it. It finds the repo, and then pulls the latest from library/ubuntu. And then it opens a bash shell directly on that newly created container. 

Running `ls -lah` can confirm that this file directory is the standard root location when you are running ubuntu. To exit, enter `exit`


<img width="495" alt="Screen Shot 2022-08-11 at 4 14 14 PM" src="https://user-images.githubusercontent.com/652627/184233984-355266d8-e6b8-4668-86d4-31017357c141.png">


List images: `docker images`

<img width="552" alt="Screen Shot 2022-08-11 at 4 17 01 PM" src="https://user-images.githubusercontent.com/652627/184234456-b29a1b65-a0fc-46d9-bd97-845b9a354609.png">


In the following example you will not be able to delete an image that is attached to a container. You have to delete the container first with: `docker rm <container id>` and then you can do `docker rmi ubuntu`


Removing an image: `docker rmi <image-name>`

<img width="621" alt="Screen Shot 2022-08-11 at 4 16 03 PM" src="https://user-images.githubusercontent.com/652627/184234295-f2ffaa1e-a370-4989-9636-a617c760abf1.png">

Btw, if you don’t delete the ubuntu image, anytime you want to start a new container with that image becomes insanely fast and easy. Just re-run docker run -it ubuntu bash and you no longer have to wait for the image to be pulled, etc. It’s already on your machine and you’ll just see a new terminal open immediately. If you do delete the image, you’ll repeat the process of downloading it, etc. 

Removing a container:
`docker rm <container id>` 

<img width="622" alt="Screen Shot 2022-08-11 at 4 20 32 PM" src="https://user-images.githubusercontent.com/652627/184234992-1bcb63cd-5227-4e2d-9037-4c796ff38926.png">



 