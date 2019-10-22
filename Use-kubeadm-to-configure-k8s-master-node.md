Use CentOS 7

Ensure iptables tooling does not use the nftables backend 


    update-alternatives --set iptables /usr/sbin/iptables-legacy

Set iptable FORWARD accept schedule

    iptables -P FORWARD ACCEPT

Install docker 18.09

[install docker-ce](https://github.com/James-Lin-prophetstor/hello-world/wiki/Docker)

    yum install -y docker-ce-18.09.9-3.el7 docker-ce-cli-18.09.9-3.el7

Set docker CRI as systemd

    cat<<EOF>/etc/docker/daemon.json
    {
      "exec-opts": ["native.cgroupdriver=systemd"]
    }
    EOF
    systemctl restart docker
    docker info | grep Cgroup

Installing kubeadm, kubelet and kubectl

    cat <<EOF > /etc/yum.repos.d/kubernetes.repo
	[kubernetes]
	name=Kubernetes
	baseurl=https://packages.cloud.google.com/yum/repos/kubernetes-el7-x86_64
	enabled=1
	gpgcheck=1
	repo_gpgcheck=1
	gpgkey=https://packages.cloud.google.com/yum/doc/yum-key.gpg https://packages.cloud.google.com/yum/doc/rpm-package-key.gpg
	EOF

	# Set SELinux in permissive mode (effectively disabling it)
	setenforce 0
	sed -i 's/^SELINUX=enforcing$/SELINUX=permissive/' /etc/selinux/config
        sed -i 's/^SELINUX=permissive$/SELINUX=disabled/'  /etc/selinux/config

	yum install -y kubelet kubeadm kubectl --disablexcludes=kubernetes

	systemctl enable --now kubelet


Some users on RHEL/CentOS 7 have reported issues with traffic being routed incorrectly due to iptables being bypassed. You should ensure net.bridge.bridge-nf-call-iptables is set to 1 in your sysctl config, e.g.

    cat <<EOF >  /etc/sysctl.d/k8s.conf
	net.bridge.bridge-nf-call-ip6tables = 1
	net.bridge.bridge-nf-call-iptables = 1
	EOF
	systemctl --system

