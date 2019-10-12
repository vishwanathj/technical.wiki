# Below were steps that I executed on my NUC7CJYH model

Once Ubuntu 18.04 is installed on NUC with having a wired network connection, follow the below steps to enable wifi on the Intel NUC:
- ```sudo apt install wpasupplicant```

- Update the /etc/netplan/50-cloud-init.yaml as below
```
network:
    ethernets:
        eno1:
            dhcp4: true
    wifis:
        wlo2:
            dhcp4: true
            access-points:
                googlewifi:
                    password: xxxxxxx
    version: 2
```

- ```sudo netplan apply```

- After a couple minutes, executing ```ip a``` will display IP address having been assigned to the wireless interface