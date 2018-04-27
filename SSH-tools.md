### PEM to ssh keys

ssh-keygen -y -f key.pem 

### Password mode to ssh access

ssh-keygen 
yum -y install sshpass
cat hosts.txt | xargs -n 1 -I HOST sshpass -p password ssh-copy-id HOST 

