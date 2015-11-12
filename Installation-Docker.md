# **Installation (Docker)**

OpenNOP-SoloWAN is able to run inside a docker container.

1. Download and install docker software. Refer to [docker's official website](https://docs.docker.com/installation) for installation.

1. Download OpenNOP-SoloWAN container

    `docker pull solowan/solowan`

1. Run OpenNOP-SoloWAN container:

    `docker run -d --privileged --net=host solowan/solowan /home/solowan/opennop/opennop-daemon/opennopd/opennopd -n`

    - Edit configuration parameters

        > docker ps -a     # Get Container ID
        > docker attach -n <container-id> vi /etc/opennop/opennop.conf
        > docker stop <container-id>    # Stop the container
        > docker start <container-id>
