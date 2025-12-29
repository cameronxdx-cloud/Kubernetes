
In this Kubernetes home lab setup, I will be using the following:
- ESXI - hypervisor
- 3 Ubuntu 20.04 virtual machines – provisioned from template
- Kubeadm to initialize and provision the Kubernetes cluster
- Flannel as the container network interface
- Installing the Kubernetes Dashboard



# kmaster 
- sudo swapoff -a 
- sudo nano /etc/fstab
- Comment out
- sudo apt install docker.io -y
- sudo apt install apt-transport-https curl -y

Let’s look at the following steps to provision the Kubernetes home lab setup:

1. Install DockerIO and change Docker to Systemd
2. Install Kubeadm
3. Initialize the Kubernetes cluster
    1. Export admin config
    2. Provision the network overlay
4. Join worker nodes
5. Install the Kubernetes Dashboard