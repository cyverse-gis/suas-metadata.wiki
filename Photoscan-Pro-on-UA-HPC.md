# Step 1: Establish your VPN connection

If you intend to use a graphic user interface (Remote Desktop) connection to the HPC, you'll need to establish a secure connection using the [UA Cisco VPN](https://it.arizona.edu/service/ua-virtual-private-network-vpn) to `vpn.hpc.arizona.edu` 

After your VPN connection is made, open a terminal window.

Make sure to use an `-X` flag if you haven't setup automatic X11 forwarding:

`username` is your UA NetID.

```
ssh -X username@login.ocelote.hpc.arizona.edu
```
If you're not using a remote desktop, you can connect through the Bastion host

```
ssh -X username@hpc.arizona.edu
```

The output should look something like this (in this example I've set up a private `ssh` key to bypass the DUO authentication step):

```
username@laptop:~$ ssh -X hpc.arizona.edu
Enter passphrase for key '/home/username/.ssh/id_rsa': 
Last login: Wed Aug 22 09:57:45 2018 from 174.18.14.0
This is a bastion host used to access the rest of the environment.

Shortcut commands to access each resource
-----------------------------------------
Ocelote:                El Gato:                
$ ocelote               $ elgato                

[username@keymaster ~]$ ocelote -X
Last login: Wed Aug 22 09:54:14 2018 from keymaster.hpc.arizona.edu
[username@login2 ~]$ 

```

Note, from the Bastion you must choose connect to the Ocelote option with the `-X` flag:

```
ocelote -X
```

## Step 2: Request a worker node

We don't want to run our jobs from the login nodes because Agisoft dominates the CPU and RAM.

Request a GPU node using the `qsub` or a bash script where `<yourgroup>` is the name of your HPC group.

`cput` is the number of hours multiplied by the number of cores, e.g. 28 cores x 10 hours = 280 hours of CPU time.

```
qsub -I -X -N jobtest -W group_list=<yourgrouphere> -q standard -l select=1:ncpus=28:mem=168gb:ngpus=1 -l cput=280:0:0 -l walltime=4:0:0 
```

After a moment something like the folowing will be returned:

```
qsub: waiting for job 1320295.head1.cm.cluster to start
qsub: job 1320295.head1.cm.cluster ready
```

After the node starts load Photoscan-Pro

```
module load photoscan-pro/1/1.4.3 
```

Step 3: start Photoscan-Pro

Either in the same terminal you started `vncserver` or a new terminal on the same GPU node

```
vglrun -c 0 photoscan.sh
``` 

### Step 7: Mounting the `/xdisk` 

If you want to work on Photoscan from your local workstation, but utilize the HPC, you will need to do a couple of things.

First, you need to move your images to the HPC file system. This is best placed in the `/xdisk/username` space.

Next, you need to mount the remote file system to your localhost so that it can see the files you want to process on the HPC

```
sshfs -o sshfs_debug tswetnam@filexfer.hpc.arizona.edu:/xdisk/tswetnam /xdisk/tswetnam
```

[UA HPC Visualization](https://docs.hpc.arizona.edu/display/UAHPC/Visualization)