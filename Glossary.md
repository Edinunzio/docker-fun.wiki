**Build** is the process of building docker images using a Dockerfile

**Container** is a runtime instance of a docker image. A Docker container consists of:
 - A docker image
 - An execution environment
 - A standard set of instructions

**Dockerfile** is a text file that contains all the commands a user can call on a command line to assemble an image

**Docker-compose** is a tool for defining and running multi container docker apps. With compose you use a yml to configure service. Then command and start services from configuration, also which ports services expose. 

**ENTRYPOINT** optional definition for the first part of the command to be run

**Image** Docker images are the basis of containers. An image is an ordered collection of root filesystem changes and the corresponding execution parameters for use within a container runtime. An image typically contains a union of layered filesystems stacked on top of each other. An image does not have state and it never changes.

**Layer** In an image, a layer is modification to the image, represented by an instruction in the Dockerfile. Layers are applied in sequence to the base image to create the final image. When an image is updated or rebuilt, only layers that change need to be updated, and unchanged layers are cached locally. 

**Service** is the definition of how you want to run your application containers in a swarm. At the most basic level, a service defines which container image to run in the swarm and which commands to run in the container. Frequently a service is a microservice within the context of some larger applications. Examples might include an HTTP server, a database, or any other type of executable program

**Tag** label applied to a docker image in a repo.

**Volume** specially designate directory within one or more containers that bypass the Union File System. Volumes are designed to persist data independent of the container;s life cycle. Docker therefore never automatically deletes volumes when you remove a container, nor will it garbage collect volumes that are no longer references by a container