To remove all images from docker

    docker rmi -f `docker image ls -q -a`