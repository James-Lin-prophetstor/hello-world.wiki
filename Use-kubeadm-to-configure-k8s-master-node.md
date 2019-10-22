use CentOS 7

Ensure iptables tooling does not use the nftables backend 


    update-alternatives --set iptables /usr/sbin/iptables-legacy

Set iptable FORWARD accept schedule

    iptables -P FORWARD ACCEPT

Install docker 18.09

    [docker](https://github.com/James-Lin-prophetstor/hello-world/wiki/Docker)

