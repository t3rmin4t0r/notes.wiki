### PEM to ssh keys

    ssh-keygen -y -f key.pem 

### Password mode to ssh access

    # ssh-keygen 
    # cat ~/.ssh/config 
      host *.hwx.site
         StrictHostKeyChecking no
    # yum -y install sshpass
    # cat hosts.txt | xargs -n 1 -I HOST sshpass -p password ssh-copy-id HOST 
    # yum -y install pdsh
    # pdsh -w^hosts.txt "hostname"