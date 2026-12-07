# Workbook and Notes written while going through labs of kubernetes-the-hard-way

- Also contains scripts I wrote while following the labs.

## Prerequizites

cd into this directory

git clone https://github.com/kelseyhightower/kubernetes-the-hard-way.git


```
sudo dnf install wget curl vim openssl git
```


## Labs

Since my setup is this

```
# IP         #FQDN                   #HOST
192.168.0.27 server.kubernetes.local matevskilabs
192.168.1.27 node-0.kubernetes.local matevskilabs-peroslaptop 10.200.0.0/24
```

matevskilabs - a VM running on host matevskilabs-workstation
matevskilabs-peroslaptop - an old laptop

I already had root ssh set up

Additionally, I set up etc/hosts like this:

- for matevskilabs-workstation: 
    - appended hosts-to-append.txt
- for matevskilabs and matevskilabs-peroslaptop:
    - executed setup-hosts-for-servers.sh
    
Note: we don't have 127.0.1.1 entries in /etc/hosts - we will see if this makes problems

For the step where I set up etcd systemd service, I needed to do some `restorecon`(selinux related) commands

```bash
root@host:~# restorecon -v /etc/systemd/system/etcd.service 
Relabeled /etc/systemd/system/etcd.service from unconfined_u:object_r:admin_home_t:s0 to unconfined_u:object_r:systemd_unit_file_t:s0
```

```bash
root@host:~# restorecon -v /usr/local/bin/etcd
Relabeled /usr/local/bin/etcd from unconfined_u:object_r:admin_home_t:s0 to unconfined_u:object_r:bin_t:s0
```

For the step where I set up kubernetes controller services, I needed to do some `restorecon`(selinu related) command

```bash
root@host:~# restorecon -v /usr/local/bin/{kube-apiserver,kube-controller-manager,kube-scheduler,kubectl}
Relabeled /usr/local/bin/kube-apiserver from unconfined_u:object_r:admin_home_t:s0 to unconfined_u:object_r:bin_t:s0
Relabeled /usr/local/bin/kube-controller-manager from unconfined_u:object_r:admin_home_t:s0 to unconfined_u:object_r:bin_t:s0
Relabeled /usr/local/bin/kube-scheduler from unconfined_u:object_r:admin_home_t:s0 to unconfined_u:object_r:bin_t:s0
Relabeled /usr/local/bin/kubectl from unconfined_u:object_r:admin_home_t:s0 to unconfined_u:object_r:bin_t:s0
```

These directories are used: `/etc/etcd`, `/var/lib/etcd`, `/etc/kubernetes`, `/var/lib/kubernetes`

For systemd services

```bash
root@host:~# restorecon -v /etc/systemd/system/kube-apiserver.service 
Relabeled /etc/systemd/system/kube-apiserver.service from unconfined_u:object_r:admin_home_t:s0 to unconfined_u:object_r:systemd_unit_file_t:s0

root@host:~# restorecon -v /etc/systemd/system/kube-controller-manager.service 
Relabeled /etc/systemd/system/kube-controller-manager.service from unconfined_u:object_r:admin_home_t:s0 to unconfined_u:object_r:systemd_unit_file_t:s0

root@host:~# restorecon -v /etc/systemd/system/kube-scheduler.service 
Relabeled /etc/systemd/system/kube-scheduler.service from unconfined_u:object_r:admin_home_t:s0 to unconfined_u:object_r:systemd_unit_file_t:s0
```

# Setting up flannel

Use the modified kube-flannel.yml under flannel/

```bash
kubectl apply -f flannel/kube-flannel.yml 
```

Modifications:
- add configmap that defines a kubeconfig file
- Change in net-conf.json:  "Network": "10.200.0.0/16",

Important: because of the way this cluster was set up, you need to adjust somethings:

- remove or backup in net.d.bak the 10-bridge.conf from worker nodes
- use the kube-controller-manager.service under flannel
    - added --allocate-node-cidrs=true \
- reboot machines: first master, then the workers

# Setting up coredns

Use modified coredns/coredns.yaml

```bash
kubectl apply -f coredns/coredns.yaml
```

Modifications:
- add configmap that defines a kubeconfig file(use https://10.0.0.1 this time)
- Variables SED-ed(replaced):
    - CLUSTER_DOMAIN=cluster.local
    - REVERSE_CIDRS=in-addr.arpa ip6.arpa
    - UPSTREAMNAMESERVER=8.8.8.8
        - value /etc/resolv.conf would result in loop, and coredns would not be started, either leave 8.8.8.8 or find value in node's /etc/resolv.conf and use that
    - remove CLUSTER_DNS_IP, let it set automatically

Important: because of the way this cluster was set up, you need to adjust somethings:

- modify kubelet configs to include (replace 10.0.0.204 with actual value if different)
```yaml
clusterDNS:
- 10.0.0.204 # this is clusterIP of kube-dns service, created by coredns manifest
clusterDomain: cluster.local
```

# Notes about my cluster

For simplicity, I had to disable firewall completely on both master and worker nodes.

On workers with alpine linux(running on mobile phone), I had to use iptables-legacy because  the kernel did not have the required modules

# General knowledge notes

L2 is network connectivity(eth, wifi)

L3 is ip connectivity

Introduction to CNI, the Container Network Interface Project - Bryan Boreham & Dan Williams
nice video for a introduction
https://www.youtube.com/watch?v=YjjrQiJOyME

Networking with Kubernetes
nice overview video
notes that pod-to-pod comunication can be done with a flat routed topology(i.e nodes advertize their ip ddresses so router can build a routing table) or using an overlay(for flexibility)
with kubernetes nodeport, regardless of which node I hit, I will access the exposed pod. Imagine a pod is deployed on node1 and I try to access it using the ip of node2, I will access it successfully.
https://www.youtube.com/watch?v=WwQ62OyCNz4

Container Networking From Scratch - Kristen Jacobs, Oracle
useful to watch before watching the next video
in the context of linux, network namespace is one instance of networkign stack: separate list of interfaces, separate iptables, separate routing table
tun0 can do anything with the ip packet. On overlay network, tun0 wraps the packet and sends it as udp on a specific port(to target the tun0 on the other side). Since behind tun0 sits a process, it can decide what to do with the packet. This means that we don't need to deal with plain ip routes set  with `ip route add`. with overlay network(tun0) set mtu to 1492(dotn from 1500) to accomodate udp size?(investigate this)
https://www.youtube.com/watch?v=6v_BDHIgOY8

Life of a Packet [I] - Michael Rubin, Google
uses the concepts explained on the previous video(the veth pairing)
nice overview and refresher of kubernetes networking- densed(packed) explanation
explains overlay with flannel
explains kubernetes Service - it provided virtual IP and sits in front of dynamic set of pods - represent automatic distributed load balance
explains what kube-proxy does
https://www.youtube.com/watch?v=0Omvgd7Hg1I

Understanding Kubernetes Networking in 30 Minutes - Ricardo Katz & James Strong
Explains in a simplistic way overview of kubernetes networking
container-to-container in a pod
pod-to-pod
kubernetes services
mentions that kube-proxy uses iptables/nftables to update rules
mentions cdi cilium/flannel that allocates ip, etc
https://www.youtube.com/watch?v=Mj04QOqAaJ8

Disable zram swap on fedora

```bash
root@host:~# swapoff -a
root@host:~# systemctl mask dev-zram0.swap 
Created symlink '/etc/systemd/system/dev-zram0.swap' → '/dev/null'.
root@host:~# reboot
root@host:~# Read from remote host host: Connection reset by peer
Connection to host closed.
client_loop: send disconnect: Broken pipe
```

Disable zram swap on alpine

```bash
root@host:~# swapon --show
root@host:~# rc-service zram-init stop
root@host:~# rc-update del zram-init
```

Disable zram swap on alpine postmarket os

```bash
root@host:~# swapon --show
root@host:~# rc-service postmarketos-zram-swap stop
root@host:~# rc-update del postmarketos-zram-swap
```

# Adding ip routes the permanent way
```shell
sudo nmcli connection modify <connection-name> +ipv4.routes "192.168.1.0/24 192.168.0.1"
sudo nmcli connection up <connection-name>
```

# Setting alioth alpine linux to work with iptables

In alioth_defconfig
```
# FOR IPTABLES TO WORK WITH modern nftables backend instead of using iptables-legacy
CONFIG_NFT_COUNTER=m
CONFIG_NFT_COMPAT=m
CONFIG_NF_TABLES_IPV4=y
CONFIG_NF_TABLES_IPV6=y
# FOR  IP_SET
CONFIG_IP_SET=m
CONFIG_IP_SET_MAX=256
CONFIG_IP_SET_BITMAP_IP=m
CONFIG_IP_SET_BITMAP_IPMAC=m
CONFIG_IP_SET_BITMAP_PORT=m
CONFIG_IP_SET_HASH_IP=m
CONFIG_IP_SET_HASH_IPPORT=m
CONFIG_IP_SET_HASH_IPPORTIP=m
CONFIG_IP_SET_HASH_IPPORTNET=m
CONFIG_IP_SET_HASH_MAC=m
CONFIG_IP_SET_HASH_NET=m
CONFIG_IP_SET_HASH_NETPORT=m
CONFIG_IP_SET_HASH_NETIFACE=m
CONFIG_IP_SET_LIST_SET=m
CONFIG_NETFILTER_XT_SET=m
```

Then build and flash postmarketos as usual

Then log in using ssh and install these

```
apk add socat conntrack-tools ipset kmod iptables
```

Then load modules before testing iptable command

```
modprobe nf_conntrack
modprobe xt_comment
modprobe xt_conntrack
modprobe ip_tables
modprobe ip_set
```

Then test with minimal iptables command

```
iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -m comment --comment "test-conntrack-and-comment" -j ACCEPT
```

Delete the iptables entry

```
iptables -D INPUT -m conntrack --ctstate ESTABLISHED,RELATED -m comment --comment "test-conntrack-and-comment" -j ACCEPT
```

Note: Seems like iptables work even without manually modprobe the modules
