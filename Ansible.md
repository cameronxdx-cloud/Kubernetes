## Centos Worker 

### Enable SSH
sudo yum install -y openssh-server
sudo systemctl start sshd
sudo systemctl enable sshd
sudo systemctl status sshd
sudo firewall-cmd --permanent --add-service=ssh
sudo firewall-cmd --reload

## Prep CentOS
sudo yum install -y
sudo yum install epel-release -y
sudo yum install ansible -y
sudo dnf install python3-pip -y


cd /etc/ansible
ls
sudo vi hosts
bottom of file 
i
[linux]

192.168.50.116
192.168.50.118

[linux:vars]

ansible_user=ansible-worker1
ansible_password=c0NtR0ll3r@n5


vi ansible.cfg
i
remove # in fromt 
host_key_checking = 
esc
:wq