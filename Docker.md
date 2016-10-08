# Running Malmo from Docker image

1. Pull the docker image by issuing 
 ```
docker pull quay.io/tambet/malmo:0.17
```
 or build it yourself by executing in `docker` folder
 ```
docker build .
```

2. Run docker container with 
 ```
docker run --net=host quay.io/tambet/malmo:0.17
```
 The docker image exposes port 10000, but mapping it to local port is not enough, because docker also wants to connect back to the client. Therefore it is easiest to start the container in host networking mode as above, which means you can just connect to port 10000 on localhost.
3. For your agent you still need to include `MalmoPython.so` in your `PYTHONPATH`, but that should be it. No additional dependencies other than gym-minecraft (and possibly cv2) are needed.