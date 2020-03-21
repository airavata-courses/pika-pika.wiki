Welcome to set up your own environment for using our system!

Login into https://iu.jetstream-cloud.org/auth/login/ and ensure your allocation is TG-CCR*****43. Make sure it ends with the number 43 and download OpenRC File v3 from the top right corner dropdown.

Ensure the Docker is running on your system. 
Firstly run the following command,

```
docker pull akshayrajvanshi1992/pika-pika-ubuntu:latest
```

Then, after that run the following command: 

```
docker run --name pika-ubuntu -v <folder-path-for-volume>:/data -it akshayrajvanshi1992/pika-pika-ubuntu "/bin/bash"
```

The "folder-path-for-volume" is the folder which your container accesses. It would be better if you make a folder on your Desktop for easy access.

When you have to login later, run this command to enter inside your container you just created:

```
docker container start pika-ubuntu
docker exec -it pika-ubuntu /bin/bash
```

Copy your OpenRC v3 file into the volume folder you created for pika-ubuntu container. Then log in again into the docker container with the exec command given above and run the following commands. 

```
cp -p /data/<OpenRC file> ~/openstack/
cd ~/openstack
source <OpenRC file>
```

Now we will create the ssh key pair to be able to access VMs in the OpenStack environment. You can name the pika-pika-api-key something else, but remember to stay consistent throughout later on when doing ssh or other commands.

It will ask you for the password, enter your IU jetstream password.

```
ssh-keygen -b 2048 -t rsa -f pika-pika-api-key -P ""
openstack keypair create --public-key pika-pika-api-key.pub pika-pika-api-key
```

Then we will create the VMs to set up our architecture.
You can replace the VM names (VM-master, VM-worker1, VM-worker2) with appropriate names as you like. 

```
openstack server create <VM-master> \
--flavor m1.quad \
--image JS-API-Featured-Ubuntu18-Feb-14-2020 \
--key-name pika-pika-api-key \
--security-group pika-pika-security-group \
--nic net-id=pika-pika-api-net \
--wait

openstack server create <VM-worker1> \
--flavor m1.quad \
--image JS-API-Featured-Ubuntu18-Feb-14-2020 \
--key-name pika-pika-api-key \
--security-group pika-pika-security-group \
--nic net-id=pika-pika-api-net \
--wait

openstack server create <VM-worker2> \
--flavor m1.quad \
--image JS-API-Featured-Ubuntu18-Feb-14-2020 \
--key-name pika-pika-api-key \
--security-group pika-pika-security-group \
--nic net-id=pika-pika-api-net \
--wait

```

Then we will assign IPs to all 3 VMs. Do this for every VM you created above like given below:

```
openstack floating ip create public
openstack server add floating ip <VM-master> <your.ip.number.here>

openstack floating ip create public
openstack server add floating ip <VM-worker1> <your.ip.number.here>

openstack floating ip create public
openstack server add floating ip <VM-worker2> <your.ip.number.here>
```

Now we have the VMs ready fully. Lets set up the Kubernetes system. For that, you'll run some Ansible playbooks.

```
cd ~/ansible
```

Now you have to replace the master_ip and worker_ip with the IPs of the master and worker VMs you created above.
Also, you have to give absolute paths of the ssh keys you created.

You have to change the hosts file for that. You open the hosts file by this command. 
```
nano hosts
```

Now replace the lines for master and worker IPs in the hosts like this:

```
master ansible_host=149.165.170.200 ansible_user=ubuntu ansible_ssh_private_key_file=~/openstack/pika-pika-api-key
```

Then, change the initials.yml file. There, change the with_file tag with your ssh public key path. First open the intials.yml file like this:

```
nano intials.yml
```

```
with_file
  - ~/openstack/pika-pika-api-key.pub    <---- absolute path of the ssh file you created (the public key)
```

Next, you can test Ansible playbooks with the help of the ping command. 

```
ansible all -m ping
```

Once you see success, you are good to run all the ansible commands. Say yes to adding the fingerprint 3 times. (once for each of the VMs)

```
ansible-playbook -i hosts ~/ansible/initials.yml
ansible-playbook -i hosts ~/ansible/kube-dependencies.yml
ansible-playbook -i hosts ~/ansible/master.yml
ansible-playbook -i hosts ~/ansible/workers.yml
```

To login into your Kubernetes master, you can do:

```
ssh -i ~/openstack/pika-pika-api-key ubuntu@<VM-master-IP>
```

To verify your Kubernetes installation, run the following command:

```
kubectl get nodes
```

You should see the master and worker nodes working now. 

Now you exit out of the VM by running the exit command. You will be back to the VM we provided to you. Then run the following command.

```
ansible-playbook -i hosts /ansible/deploy.yml
```

If you login into master node in Kubernetes, you will see all the pods being created in the system. Use this command again

```
ssh -i ~/openstack/pika-pika-api-key ubuntu@<VM-master-IP>
```

You can now access the application by going to kubernetes-master-ip:30003.



