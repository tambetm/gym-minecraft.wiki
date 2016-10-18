# Running Malmo from Docker image

1. Pull the docker image by issuing 
 ```
docker pull quay.io/tambet/malmo:0.17
```
 or build it yourself by executing in `docker` folder
 ```
docker build -t quay.io/tambet/malmo:0.17 .
```

2. Run docker container with 
 ```
docker run --net=host quay.io/tambet/malmo:0.17
```
 The docker image exposes port 10000, but mapping it to local port is not enough, because docker also wants to connect back to the client. Therefore it is easiest to start the container in host networking mode as above, which means you can just connect to port 10000 on localhost.

3. For your agent you still need to include `MalmoPython.so` in your `PYTHONPATH`, but that should be it. No additional dependencies other than gym-minecraft are needed.

4. If you are not able to stop the Malmo environment using Ctrl+C, then you need to kill the Docker container manually. First run `docker ps` and you should see something like this:
 ```
CONTAINER ID        IMAGE                       COMMAND                CREATED             STATUS              PORTS               NAMES
6b21f985bccc        quay.io/tambet/malmo:0.17   "\"/bin/sh -c 'xvfb-   48 seconds ago      Up 47 seconds       10000/tcp           mad_wozniak         
```

 Now to kill the container run `docker kill 6b21f985bccc` where `6b21f985bccc` is the container id. Verify with `docker ps` that it is not running any more.