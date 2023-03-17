Welcome to the ansible wiki!

# Setting up Ansible Control Node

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

4. Setup the Inventory file
```
sudo nano /etc/ansible/hosts
```

`Sample Ansible hosts file:`
`[servers]`
`server ansible_host=192.168.1.122`
`server2 ansible_host=192.168.1.123`
`server3 ansible_host=192.168.1.124`

`[all:vars]`
`ansible_python_interpreter=/usr/bin/python3`

This parameter makes sure the remote server uses the /usr/bin/python3 Python 3 executable

5. Verify your inventory
```
$ ansible-inventory --list -y
all:
  children:
    servers:
      hosts:
        server1:
          ansible_host: 192.168.1.121
          ansible_python_interpreter: /usr/bin/python3
        server2:
          ansible_host: 192.168.1.122
          ansible_python_interpreter: /usr/bin/python3
        server3:
          ansible_host: 192.168.1.123
          ansible_python_interpreter: /usr/bin/python3
    ungrouped: {} 
```







