# Requirements
Before running the `Cluster-ELK-Ansible` tool you have to do these steps:
## 1. At least 3 node
Specifications:
* CentOS 7 
* Accessible with SSH
* SSH Key must be imported
## 2. Ansible
You have to install Ansible on the client, which system you want to run the playbook.
On every machine which has python, you can install ansible easily with `python pip`.
**Linux (Debian/Ubuntu/CentOS/Redhat/Fedora/etc..):**
```
pip install ansible
```
Otherwise, you can check Ansible documentation for further information: [How to install ansible]( https://docs.ansible.com/ansible/latest/installation_guide/intro_installation.html)

## 3. Create inventory file
To deploy ELK Cluster with `Cluster-ELK-Ansible` you have to create an Ansible inventory with the proper format. For example an inventory file should be looks like this: 
```
[ELK_CLUSTER]
ELK-01 ansible_host=172.20.16.11 ansible_user=root ansible_port=60011 es_node_name=ELK-01 es_cluster_node=master es_cluster_name=MY_LITTLE_CLUSTER 
ELK-02 ansible_host=172.20.16.12 ansible_user=root ansible_port=60012 es_node_name=ELK-02 es_cluster_node=data es_cluster_name=MY_LITTLE_CLUSTER
ELK-03 ansible_host=172.20.16.13 ansible_user=root ansible_port=60013 es_node_name=ELK-03 es_cluster_node=data es_cluster_name=MY_LITTLE_CLUSTER

```