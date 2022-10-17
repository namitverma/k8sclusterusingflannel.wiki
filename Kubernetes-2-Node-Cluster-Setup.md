
# Creating a two node Cluster in ubuntu using Kubeadm and Flannel

PREREQUISITES:
Need two virtual machines with ubuntu installed, with the following specifications.
For Master Node: 2vCPU, 2GB RAM, 20GB Storage.
For Worker Node: 1vCPU, 1GB RAM, 20GB Storage.

## On Both Master and Workers Node:
1.	Login as root 

`**sudo su –**`
              
you need to perform all the commands as root user.

2.	Disable Firewall

`**ufw disable**`

Check the status if its  “inactive” or not

`**ufw status**`

3.	Disable Swap

`**swapoff -a**`

`**sed -i '/swap/d' /etc/fstab**`

4.	Update sysctl settings for kubernetes networking

`**cat >>/etc/sysctl.d/kubernetes.conf<<EOF**`
`**net.bridge.bridge-nf-call-ip6tables = 1**`
`**net.bridge.bridge-nf-call-iptables = 1**`
`**EOF**`

`**sysctl –system**`

5.	Installing Docker Engine
Execute these 5 commands one by one 


`** apt install -y apt-transport-https ca-certificates curl gnupg-agent software-properties-common**`

`** curl -fsSL https://download.docker.com/linux/ubuntu/gpg | apt-key add -**`

`** add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"**`

`** apt update**`

`** apt install -y docker.io**`



## Kubernetes Setup

1.	Add Apt Repository

`**curl -s https://packages.cloud.google.com/apt/doc/apt-key.gpg | apt-key add –**`

`** echo "deb https://apt.kubernetes.io/ kubernetes-xenial main" > /etc/apt/sources.list.d/kubernetes.list**`


2.	Installing Kubernetes Component

`**apt update && apt install kubeadm kubelet kubectl **`




## ON MASTER NODE ONLY

1.	Check the ip address of master node using “ ifconfig “.
2.	Now we need to initiate our Kubeadm using the following command. Make sure to provide your Master node ip address on the following command.

`**kubeadm init --apiserver-advertise-address=(YOUR IP ADDRESS) --pod-network-cidr=10.244.0.0/16 --ignore-preflight-errors=all**`

3.	After that Execute the following commands

`**mkdir -p $HOME/.kube**`

`**sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config**`

`**sudo chown $(id -u):$(id -g) $HOME/.kube/config**`

4.	Deploy Flannel network

`**kubectl apply -f https://raw.githubusercontent.com/flannel-io/flannel/master/Documentation/kube-flannel.yml**`

5.	Cluster Join Command

`**kubeadm token create --print-join-command**`


## ON Worker Nodes

1.	After executing the token command on master node you will be given with a token output

Just Like This:

kubeadm join 192.168.1.3:6443 --token m0dr9x.qz1njp8f6chdwa2r --discovery-token-ca-cert-hash sha256:6d49b7c2129c4c1a4a5bd2bcc03900d05c6a15ec5049fd37252286ca5e4c7aca


2.	Execute your token in the worker node to connect the worker to master.
Nginx Deployment (without yaml)

Use “Kubectl get deployments” and “Kubectl get services” to verify you don’t have nginx development or device running. 
1.	Create Nginx deployment using the following command.

`**Kubectl create deployment nginx –image=nginx**`



## This command will create a nginx deployment with the latest version of nginx.

2.	Verify if the deployment is up and running. using the following command

`**Kubectl get deployments**` (wait till the deployments are up and running).

 

3.	To get more information about the deployment use the following command

**`Kubectl describe deployment nginx`**

4.	Now to make the nginx deployment accessible through web. By default, kubernetes doesn’t allow it publicly, for that we need to create to create a service. 

Here we are creating a specific type of service which is nodeport. 

To do so execute the following command.

`**Kubectl create service nodeport nginx --tcp=80:80**`

5.	To verify use the following command.

`**Kubectl get service**`

 

6.	After executing the above command your service is up and running. Check the port for the nginx nodeport service and verify whether it is accessible through web or not.

To do so use the URL as:  (MASTER MACHINE IP) : (PORT).
For e.g. in my case:
My master IP is: 192.168.2.204 and the port I get is 31711
My URL would be: 192.168.2.204:31711


7.	Verify it by using in your browser:




 










## NGINX Deployment (with yaml)

1.	For this we have to create a yam file which will help us create deployment and service for nginx.

2.	In this case we are creating a file in /tmp/ you can create anywhere you want.

3.	Use the following command to create and edit the file.

Vi /tmp/nginx.yml

4.	This will open a vim interface. Press “ i “ to change it into the insert mode and start typing the content for the file.

Paste the following code for nginx deployment:



`apiVersion: v1`
`kind: Service`
`metadata:`
  `name: nginx-service`
`spec:`
  `type: NodePort`
  `selector:`
    `app: nginx-app`
    `type: front-end`
  `ports:`
    `- port: 80`
      `targetPort: 80`
      `nodePort: 30011`
`---`
`apiVersion: apps/v1`
`kind: Deployment`
`metadata:`
  `name: nginx-deployment`
  `labels:`
    `app: nginx-app`
    `type: front-end`
`spec:`
  `replicas: 3`
  `selector:`
    `matchLabels:`
      `app: nginx-app`
      `type: front-end`
  `template:`
    `metadata:`
      `labels:`
        `app: nginx-app`
        `type: front-end`
    `spec:`
      `containers:`
        `- name: nginx-container`
          `image: nginx:latest`





After that press ESC to exit the insert mode and type “ :wq! ” to save and exit the vim interface.

5.	Verify the content of file using 

Cat /tmp/nginx.yml 


6.	Run the following command to create pods.

`**Kubectl create -f /tmp/nginx.yml**`

The output will be 

 


7.	Check if the pods are running or not using 

`**Kubectl get pods**`

If not wait for them to ready.

 
8.	Validate by running the following command


**Kubectl exec (your pod name) – curl http://localhost/**
















































































































































































































































