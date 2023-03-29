1. Create a Ubuntu 22.04 LTS VM as the Ansible Control Node

2. Install Ansible
```
sudo apt-get update
sudo apt-get upgrade
sudo apt-get install ansible
```

3. Verify that Ansible has been installed
```
$ ansible --version
ansible 2.10.8
  config file = None
  configured module search path = ['/home/xxxx/.ansible/plugins/modules', '/usr/share/ansible/plugins/modules']
  ansible python module location = /usr/lib/python3/dist-packages/ansible
  executable location = /usr/bin/ansible
  python version = 3.10.6 (main, Nov 14 2022, 16:10:14) [GCC 11.3.0]
```

4. Setup managed nodes using [Alpine Linux VM](https://github.com/jyhchyang/ansible/wiki/Setting-up-Ansible-Managed-Node-using-Alpine-Linux) 

5. Generate a SSH key for the managed node
```
$ ssh-keygen -t ed25519

```

6. Transfer the SSH key to each of managed node (i.e. server1, server2, server3)
```
ssh-copy-id -i ~/.ssh/id_ed25519.pub root@[IP of the managed node]
```
For example:
```
$ ssh-copy-id -i ~/.ssh/id_ed25519.pub root@192.168.1.125
/usr/bin/ssh-copy-id: INFO: Source of key(s) to be installed: "/home/chanjc/.ssh/id_ed25519.pub"
/usr/bin/ssh-copy-id: INFO: attempting to log in with the new key(s), to filter out any that are already installed
/usr/bin/ssh-copy-id: INFO: 1 key(s) remain to be installed -- if you are prompted now it is to install the new keys
root@192.168.1.125's password: 

Number of key(s) added: 1

Now try logging into the machine, with:   "ssh 'root@192.168.1.125'"
and check to make sure that only the key(s) you wanted were added.
```

7. Setup the Inventory file
```
sudo nano /etc/ansible/hosts
```

Sample Ansible hosts file:
```
[servers]
server ansible_host=192.168.1.125
server2 ansible_host=192.168.1.126
server3 ansible_host=192.168.1.127

[all:vars]
ansible_python_interpreter=/usr/bin/python3
```

This parameter makes sure the remote server uses the /usr/bin/python3 Python 3 executable

8. Verify your inventory
```
$ ansible-inventory --list -y
all:
  children:
    servers:
      hosts:
        server1:
          ansible_host: 192.168.1.125
          ansible_python_interpreter: /usr/bin/python3
        server2:
          ansible_host: 192.168.1.126
          ansible_python_interpreter: /usr/bin/python3
        server3:
          ansible_host: 192.168.1.127
          ansible_python_interpreter: /usr/bin/python3
    ungrouped: {}
```

We are ready to use Ansible to managed our Alpine Linux Nodes.




