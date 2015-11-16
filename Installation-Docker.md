# **Installation (Docker)**

OpenNOP-SoloWAN is able to run inside a docker container.

1. Install Docker software. Refer to [docker's official website](https://docs.docker.com/installation) for installation.

1. Download OpenNOP-SoloWAN container

 `docker pull solowan/solowan`

1. Run OpenNOP-SoloWAN container:

 `docker run -d --privileged --net=host solowan/solowan start-opennop LOCAL_ID`

 With LOCAL_ID you can determinate the local identificator for the optimizer. Example: 1.1.1.1


### Useful commands

   * Get Container ID =>  `docker ps -a`
   * Stop Container ===>  `docker stop <container-id>`
   * Start Container ==>  `docker start <container-id>`
