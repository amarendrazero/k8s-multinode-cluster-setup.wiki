# Explanation of common-setup-master-slave.sh

:eyes:Here's a breakdown of what each section does:

## :point_right: Disabling Swap and Installing Dependencies
> ### swapoff -a
> ### dnf install -y iproute-tc

The script starts by disabling swap memory (swapoff -a) and installing the iproute-tc package using dnf (the package manager for RPM-based systems). This package provides advanced networking tools.


## :point_right: Loading Kernel Modules
> ### modprobe overlay
> ### modprobe br_netfilter
The script loads two kernel modules: overlay and br_netfilter. The overlay module is required for Docker and Kubernetes, while br_netfilter is needed for bridged networking.


## :point_right: Configuring Kernel Modules to Load at Boot

> ### cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf
> ### overlay
> ### br_netfilter
> ### EOF

This section creates a configuration file (/etc/modules-load.d/k8s.conf) that ensures the overlay and br_netfilter kernel modules are loaded at boot time.


## :point_right: Configuring System Settings

> ### cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
> ### net.bridge.bridge-nf-call-iptables  = 1
> ### net.ipv4.ip_forward                 = 1
> ### net.bridge.bridge-nf-call-ip6tables = 1
> ### EOF

> ### sysctl --system
This section creates another configuration file (/etc/sysctl.d/k8s.conf) that sets three system settings:

1. net.bridge.bridge-nf-call-iptables = 1: enables IP tables for bridged networking
1. net.ipv4.ip_forward = 1: enables IP forwarding
1. net.bridge.bridge-nf-call-ip6tables = 1: enables IP6 tables for bridged networking

The sysctl --system command applies these settings system-wide.


## :point_right:  Disabling SELinux Enforcing Mode
> ### setenforce 0
> ### sed -i 's/^SELINUX=enforcing$/SELINUX=permissive/' /etc/selinux/config
This section disables SELinux (Security-Enhanced Linux) enforcing mode by setting it to permissive mode. This is done to avoid potential issues with Kubernetes.


## :point_right:  Defining Variables and Creating YUM Repositories
> ####  KUBERNETES_VERSION=v1.29
> #### PROJECT_PATH=prerelease:/main

> #### cat <<EOF | tee /etc/yum.repos.d/kubernetes.repo
> #### [kubernetes]
> #### name=Kubernetes
> #### baseurl=https://pkgs.k8s.io/core:/stable:/$KUBERNETES_VERSION/rpm/
> #### enabled=1
> #### gpgcheck=1
> #### gpgkey=https://pkgs.k8s.io/core:/stable:/$KUBERNETES_VERSION/rpm/repodata/repomd.xml.key
> #### EOF

> #### cat <<EOF | tee /etc/yum.repos.d/cri-o.repo
> #### [cri-o]
> #### name=CRI-O
> #### baseurl=https://pkgs.k8s.io/addons:/cri-o:/$PROJECT_PATH/rpm/
> #### enabled=1
> #### gpgcheck=1
> #### gpgkey=https://pkgs.k8s.io/addons:/cri-o:/$PROJECT_PATH/rpm/repodata/repomd.xml.key
> #### EOF
This section defines two variables: KUBERNETES_VERSION and PROJECT_PATH. It then creates two YUM repositories:

1. kubernetes.repo: points to the Kubernetes repository for the specified version.
1. cri-o.repo: points to the CRI-O (Container Runtime Interface) repository for the specified project path.

## :point_right:  Installing Kubernetes and CRI-O

> #### dnf install -y cri-o kubelet kubeadm kubectl
This section installs the CRI-O, kubelet, kubeadm, and kubectl packages using dnf.

## :point_right:  Enabling and Starting Services

> #### systemctl enable --now crio
> #### systemctl enable --now kubelet
Finally, the script enables and starts the crio and kubelet services using systemctl.