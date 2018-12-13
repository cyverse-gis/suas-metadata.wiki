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

# Step 2: Request a Small Server Worker node

We don't want to run our jobs from the login nodes because Agisoft dominates the CPU and RAM.

We are going to request a couple of different types of nodes. 

First, we need a basic node with only 1 or 2 CPU and about 16 GB of RAM to run the Agisoft Network Server.

This server will orchestrate the jobs between the Graphic User Interface running in a remote desktop, and the headless GPU worker nodes.

Note, I'm selecting the `-q standard` priority job queue. We cannot risk this server node being taken away by the scheduler (by a higher priority job request) during network processing.

```
qsub -X -I -N photoscan-server-node-1 -m bea -W group_list=<yourgroupname> -q standard -l select=1:ncpus=2:mem=16gb -l cput=48:0:0 -l walltime=24:0:0 -l place=pack:shared
```

After a moment something like the folowing will be returned:

```
qsub: waiting for job 1320295.head1.cm.cluster to start
qsub: job 1320295.head1.cm.cluster ready
[username@i8n21 ~]$
```

**IMPORTANT: note in this example, the job is on node `i8n21` - this is a unique name for your job and the name of the Server node that all of your other GPU and Remote Desktop nodes are going to connect back to.** 

At this point you need to load the license server and Photoscan-Pro installation in the shared modules.

```
module load photoscan-pro/1/1.4.3 
```

Last, start Photoscan as a headless Server process (we're going to connect graphically to this server using our Remote Desktop)

```
photoscan.sh --server --dispatch i8n21.ocelote.hpc.arizona.edu --control i8n21.ocelote.hpc.arizona.edu --root /xdisk/$USER
```
If successful, you should see verbose output which looks like this:

```
Starting Network Server
Agisoft PhotoScan Professional Version: 1.4.3 build 6488 (64 bit)
Platform: Linux
CPU: Intel(R) Xeon(R) CPU E5-2695 v3 @ 2.30GHz (server)
CPU family: 6 model: 63 signature: 306F2h
RAM: 188.6 GB
binding socket: family=AF_INET (IPv4) type=SOCK_STREAM protocol=IPPROTO_TCP
binding socket: family=AF_INET (IPv4) type=SOCK_STREAM protocol=IPPROTO_TCP
waiting for incoming connections...waiting for incoming connections...
```
Congratulations, you're 1/3 of the way there!

# Step 3: Request GPU worker node(s)

Repeat Step #1, you're going to need to `ssh -X` into the HPC with a new connection.

This time, you're going to request a GPU node using the `qsub` or a bash script where `<yourgroup>` is the name of your HPC group.

`cput` is the number of hours multiplied by the number of cores, e.g. 28 cores x 10 hours = 280 hours of CPU time.

`-q windfall` is the un-charged priority queue, this will not cost you any hours on your monthly allocation. Unless you're in a real time crunch to get your models built, `windfall` should be used. 

```
qsub -I -X -N jobtest -W group_list=<yourgrouphere> -q windfall -l select=1:ncpus=28:mem=168gb:ngpus=1 -l cput=280:0:0 -l walltime=10:0:0 
```
Once your node is available, again load the Photoscan-pro module

```
module load photoscan-pro/1/1.4.3
```

This time you're going to start Photoscan-pro as a `node`, connecting it back to the Server you set up in the last step. In this example, its connecting to a server running on `i8n21` using the default port number. We are also setting the `--root` drive space on the HPC's shared `/xdisk`. 

``` 	
photoscan.sh --node --dispatch i8n21.ocelote.hpc.arizona.edu --capability any --cpu_enable 1 --gpu_mask 1 --root /xdisk/$USER

```
You can go back to the terminal window where you're running the Server to see if your node has connected:

(note: this example is from a running job doing dense reconstruction)

```
Starting Network Node
Agisoft PhotoScan Professional Version: 1.4.3 build 6488 (64 bit)
Platform: Linux
CPU: Intel(R) Xeon(R) CPU E5-2680 v4 @ 2.40GHz (server)
CPU family: 6 model: 79 signature: 406F1h
RAM: 251.7 GB
GPU device mask: 1
CPU enable: yes
Absolute paths: no
Base path: /xdisk/username
connected to 10.140.117.34:5841
registration accepted
BuildDepthMaps.buildDepthMaps (27/100): quality = Ultra high, depth filtering = Mild
loaded depth map partition in 3.28758 sec
Using device: Tesla P100-PCIE-16GB, 56 compute units, 16276 MB global memory, compute capability 6.0
  driver version: 9000, runtime version: 5050
  max work group size 1024
  max work item sizes [1024, 1024, 64]
Using CUDA device 'Tesla P100-PCIE-16GB' in concurrent. (2 times)


```

# Step 4: Connecting your GUI to the Server

You probably want to run Photoscan graphically from your Desktop, or from a Remote Desktop. That way you can actually see what the models look like that you're generating.

Start Photoscan how you normally do on your desktop.

Go to the **Tools -> Preferences -> Network**

Check the box for Network Processing. 

Enter the node ID of the Photoscan Network Server, e.g. `i8n21`, followed by the `ocelote.hpc.arizona.edu` 

If you've started everything on the default ports, leave these and change nothing.

Select the `/xdisk/username` where your projects are saved on the HPC shared file system.

If you're going to use multiple GPU nodes, you can turn on **Fine-level Task Distribution** options. 

# Step 5: Mounting the `/xdisk` 

To work on data with the Photoscan-Pro Network configuration, your data must be on a shared file system.

In our example, we're using the UA HPC's `/xdisk` 

If you haven't done so, [create your `/xdisk`](https://docs.hpc.arizona.edu/display/UAHPC/Using+xdisk) now.

If you're running the GUI from a Remote Desktop on the HPC system, you should have the `/xdisk` mounted in your desktop already. If you're connecting from another desktop server, you'll need to mount the `/xdisk` to that machine. 

We recommend using [SSH Fuse Mount File System](https://www.digitalocean.com/community/tutorials/how-to-use-sshfs-to-mount-remote-file-systems-over-ssh).

After you've installed `sshfs` you can connect using these options, where `$USER` is your NetID:

```
sshfs -o sshfs_debug $USER@filexfer.hpc.arizona.edu:/xdisk/$USER /xdisk/$USER
```

You will be queried to enter your UA `ssh` key and password.