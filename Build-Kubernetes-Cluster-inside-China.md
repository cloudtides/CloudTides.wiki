# Step One
```bash
# 使得 apt 支持 ssl 传输
apt update && apt install -y apt-transport-https

# 下载 gpg 密钥
curl https://mirrors.aliyun.com/kubernetes/apt/doc/apt-key.gpg | apt-key add -

# 添加 k8s 镜像源
cat << EOF >/etc/apt/sources.list.d/kubernetes.list
> deb https://mirrors.aliyun.com/kubernetes/apt/ kubernetes-xenial main
> EOF

# 安装kubelet, kubectl
apt update && apt install -y kubelet kubectl

# 关掉swap
swapoff -a

```

- **Reasons to close SWAP**
    - swap prevents OOM by storing some memory data to disk when memory runs out
    - This degrades performance and makes it difficult to detect the cause
    - For clustered services (such as ETCD), it is better to fail an instance than to fail the entire cluster (etCD does not fail, but the quality of service is poor)

# Step Two
If any error occurs during initialization and the initialization is terminated, reset with **kubeadm reset** and then reinitialize

## set up master node
```bash
# 安装kubeadm
apt install -y kubeadm

# 初始化master节点
kubeadm init \
--apiserver-advertise-address=<your host address> \ #apiserver的部署地址；最好是内网IP
--image-repository registry.aliyuncs.com/google_containers \ #从国内的镜像源拉取
--pod-network-cidr=10.244.0.0/16 # 使用flannel网络方案必须这样设定
# --kubernetes-version=v1.17.0 # 安装指定版本
# --ignore-preflight-errors=<错误名> 忽律初始化错误，例如NumCPU

# 根据提示执行以下命令
# 将刚刚部署生成的集群安全配置文件，保存到当前用户的.kube 目录下，kubectl会使用这个目录下的授权信息访问集群
export KUBECONFIG=/etc/kubernetes/admin.conf
cp -i /etc/kubernetes/admin.conf ~/.kube/config
chown $(id -u):$(id -g) $HOME/.kube/config

# 部署网络
kubectl apply -f https://raw.githubusercontent.com/coreos/flannel/master/Documentation/kube-flannel.yml

# 检查健康性
kubectl get pod --all-namespaces
kubectl get nodes
```
## set up slave node
```bash
# 在master初始化时会生成token，如果不记得了可以通过下面的命令获取
kubeadm token create --print-join-command
# nodes节点加入master集群
kubeadm join xxxx --token xxxx --discovery-token-ca-cert-hash sha256:xxxx

# kubeadm搭建完环境之后会删除nodes节点上的admin.conf的认证配置文件，如果需要在nodes节点上使用kubectl查询资源，需要将master节点的admin.conf 拷贝到nodes节点
scp /etc/kubernetes/admin.conf <node>:/etc/kubernetes
export KUBECONFIG=/etc/kubernetes/admin.conf

# 如果加入后状态保持not ready，用以下命令查错
kubectl describe node <node name>
# 一般错误是因为node节点没安装网络
kubectl apply -f https://raw.githubusercontent.com/coreos/flannel/master/Documentation/kube-flannel.yml
```
