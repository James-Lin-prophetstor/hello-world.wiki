use CentOS 7

Ensure iptables tooling does not use the nftables backend 


    update-alternatives --set iptables /usr/sbin/iptables-legacy

Set iptable FORWARD accept schedule

    iptables -P FORWARD ACCEPT

Install docker 18.09

[docker](https://github.com/James-Lin-prophetstor/hello-world/wiki/Docker)

    yum install -y docker-ce-18.09.9-3.el7 docker-ce-cli-18.09.9-3.el7
