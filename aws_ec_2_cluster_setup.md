# AWS EC2 Cluster Setup Guide

Launch and configure a 4-node EC2 cluster (1 master + 3 slaves) with passwordless SSH access.
* <span style="background-color: #FFD580">AWS Management Console</span>
* <span style="background-color: lightgreen">Local Machine</span>
* <span style="background-color: lightblue">Virtual Cluster</span>
    - <span style="background-color: pink">Master Node</span>
    - <span style="background-color: #D8BFD8">Slave Nodes</span>

| Step | Goal | Action |
|------|------|--------|
| 1 | Create a cluster | <span style="background-color: lightblue">Launch 4 EC2 instances: 1 master + 3 slaves (Ubuntu Server AMI - Free tier eligible, t3micro - Free tier eligible).</span> |
| 2 | Securely connect from your machine | <span style="background-color: #FFD580">Create and download the PEM key (ex., intro-to-BD.pem)</span> and <span style="background-color: lightgreen">store it safely on your machine in your working directory.</span> |
| 3 | Allow external SSH access | <span style="background-color: #FFD580">Configure the EC2 security group: add an inbound SSH rule with source = My IP.</span> |
| 4 | Allow internal communication between nodes | <span style="background-color: #FFD580">Add another inbound rule in the same security group: All traffic with source = security group itself (so nodes can talk to each other).</span> |
| 5 | Obtain public IPs for SSH access | <span style="background-color: #FFD580">In AWS Console → EC2 → Instances → Under Public IPv4 address column, copy the public IP of each instance.</span> |
| 6 | Obtain private IPs for inter-node communication | <span style="background-color: #FFD580">In AWS Console → EC2 → Instances → Networking tab, copy the Private IPv4 address of each instance. These will be used to populate /etc/hosts.</span> |
| 7 | Create SSH config file for convenience | <span style="background-color: lightgreen">On your local machine, create `~/.ssh/config` and populate it with your cluster nodes and PEM file. This allows you to SSH with just `ssh <node>`:</span>

```bash
Host master
    HostName <master-public-ip>
    User ubuntu
    IdentityFile ~/<working-dir>/intro-to-BD.pem

Host slave1
    HostName <slave1-public-ip>
    User ubuntu
    IdentityFile ~/<working-dir>/intro-to-BD.pem

Host slave2
    HostName <slave2-public-ip>
    User ubuntu
    IdentityFile ~/<working-dir>/intro-to-BD.pem

Host slave3
    HostName <slave3-public-ip>
    User ubuntu
    IdentityFile ~/<working-dir>/intro-to-BD.pem
```

 Step | Goal | Action |
|------|------|--------|
| 8 | SSH into instances from your machine | Run `ssh master` (or `ssh slave1`, etc.) — thanks to the SSH config, you no longer need to type `-i intro-to-BD.pem`. |
| 9 | Copy PEM key to master node | Use `scp` to copy the PEM key from your local machine into the master node: <br>`scp intro-to-BD.pem master:~/` |
| 10 | Rename hostnames for efficiency | On each instance: `sudo -i`, `hostnamectl set-hostname master` (or slave1, slave2, slave3). Then logout/login to apply. |
| 11 | Allow SSH by hostname | Edit /etc/hosts on all nodes with private IPs:|
```bash
 172.31.x.x master
 172.31.x.x slave1
 172.31.x.x slave2
 172.31.x.x slave3.
 ```
  Step | Goal | Action |
|------|------|--------|
| 12 | Restrict SSH directory permissions | On each instance: `chmod 700 ~/.ssh` — ensures only the user can access their .ssh directory. |
| 13 | Create or update authorized_keys file | On each instance: `touch ~/.ssh/authorized_keys` to create the file if it doesn’t exist. |
| 14 | Restrict SSH file permissions | On each instance: `chmod 600 ~/.ssh/authorized_keys` — ensures only the user can read/write the authorized keys file. |
| 15 | Generate SSH keys (for passwordless SSH to slaves) | On master node: `ssh-keygen -t rsa -b 4096`. |
| 16 | Ensure each slave is reachable with PEM key | SSH once to each slave from master: `ssh -i intro-to-BD.pem ubuntu@<slave1-private-ip>` — this adds them to known_hosts (repeat for slave2, slave3) |
| 17 | Enable passwordless SSH to slaves | On master: `ssh-copy-id -i ~/.ssh/id_rsa.pub ubuntu@slave1` (repeat for slave2, slave3). |
| 18 | Verify SSH trust relationships | From master: run `ssh slave1`, `ssh slave2`, `ssh slave3` — ensure no password is required. |
| 19 | Verify all nodes are up | Check in AWS Console → Instances page → ensure Running state and 2/2 checks passed. |
| 20 | Repeatability | Optionally create an EC2 Launch Template in AWS for consistent future launches with the same settings. |