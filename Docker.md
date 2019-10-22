uninstall old docker

    sudo yum -y remove docker \
                    docker-client \
                    docker-client-latest \
                    docker-common \
                    docker-latest \
                    docker-latest-logrotate \
                    docker-logrotate \
                    docker-engine

add repository on CentOS 7

    sudo yum-config-manager \
    --add-repo \
    https://download.docker.com/linux/centos/docker-ce.repo

install required packages

    sudo yum install -y yum-utils \
    device-mapper-persistent-data \
    lvm2

list docker packages

    yum list docker-ce --showduplicates | sort -r
    docker-ce.x86_64            3:19.03.4-3.el7                     docker-ce-stable
    docker-ce.x86_64            3:19.03.3-3.el7                     docker-ce-stable
    docker-ce.x86_64            3:19.03.2-3.el7                     docker-ce-stable
    docker-ce.x86_64            3:19.03.1-3.el7                     docker-ce-stable
    docker-ce.x86_64            3:19.03.0-3.el7                     docker-ce-stable
    docker-ce.x86_64            3:18.09.9-3.el7                     docker-ce-stable

install docker-ce

    yum -y install docker-ce-19.03.4-3.el7 docker-ce-cli-19.03.4-3.el7

start and enable the docker service

    sudo systemctl start doceker ; sudo systemctl enable docker

remove docker-ce

    sudo yum -y remove docker-ce docker-ce-cli
    sudo rm -rf /var/lib/docker
