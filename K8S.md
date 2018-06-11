## Installing Kubernetes on different linux distros

### CentOS
* install ntp service
  * `yum install -y ntp`
  * `systemctl enable ntpd && systemctl start ntpd && systemctl status ntpd`
* add master and minion IPs to `/etc/hosts` for name resolution
* `iptables` and `firewalld` modifications
* install `etcd`, `kubernetes` and `docker`
  * add repository for latest k8s, docker
    * `vim /etc/yum.repos/virt7-docker-common-release.repo`
    * ```
      [virt7-docker-common-release]
      name=virt7-docker-common-release
      baseurl=http://cbs.centos.org/repos/virt7-docker-common-release/x86_64/os/
      gpgcheck=0
      ```
    * `yum update`
  * enable repo and install
    * `yum install --enablerepo=virt7-docker-common-release etcd kubernetes docker`
* configure master controller
  * `cd /etc/kubernetes && vim config`
    * `KUBE_MASTER="--master=http://<masterdns>:8080"`
    * `KUBE_ETCD_SERVERS="--etcd-servers=http://<masterdns>:2379"`