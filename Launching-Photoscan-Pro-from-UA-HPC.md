# Setting up VirtualGL and TurboVNC 

To connect a desktop visualization to the GPU instances running on the HPC we need to set up a couple of programs on our localhost (client) machines first.

[VirtualGL](https://virtualgl.org) is an open source toolkit that gives any Unix or Linux remote display software the ability to run OpenGL applications with full 3D hardware acceleration. VirtualGL is run on both the server and client for sending the display over the internet.

[TurboVNC](https://turbovnc.org/) is tuned to provide peak performance for 3D and video workloads.

## Install VirtualGL and TurboVNC

https://www.vscentrum.be/client/multiplatform/turbovnc

https://virtualgl.org/vgldoc/2_1_3/

[Ubuntu installation instructions](https://gist.github.com/cyberang3l/422a77a47bdc15a0824d5cca47e64ba2)

[VirtualGL use on Ubuntu](https://github.com/aancel/admin/wiki/VirtualGL-on-Ubuntu)

Download the following packages for the server:
* The .deb package for VirtualGL on [sourceforge](http://sourceforge.net/projects/virtualgl/files/)
* The .deb package for TurboVNC on [sourceforge](http://sourceforge.net/projects/turbovnc/files/)

```

```

# Remote Desktop setup for Mac OS X

## Step 1: Establish your VPN to UA HPC

Using a Cisco Security Client or other VPN, connect to `vpn.hpc.arizona.edu`

After your connection is made, open another terminal window (or use the same one as above - just don't lose that IP address).

Make sure to use an `-X` flag if you haven't setup automatic X11 forwarding:

```
ssh -X $USER@login.ocelote.hpc.arizona.edu
```

You should now be on the login node for Ocelote.

## Step 2: Request a worker node

We don't want to run our jobs from the login nodes because Agisoft can dominate the CPU, and we also want to do some visualization with the GPUs.

Request a GPU node using the `qsub` or a bash script where `<yourgroup>` is the name of your HPC group.

```
qsub -I -X -N jobtest -W group_list=<yourgroup> -q standard -l select=1:ncpus=28:mem=168gb:ngpus=1 -l cput=1:0:0 -l walltime=1:0:0 
```

After a moment something like the folowing will be returned:

```
qsub: waiting for job 1320295.head1.cm.cluster to start
qsub: job 1320295.head1.cm.cluster ready
```

After the node starts load these two modules

```
module load cuda80/gdk
module load photoscan-pro/1
```

## Step 3: Start a VirtualGL server

Start VirtualGL on the GPU node (server). 

```
vncserver
```

The output should look something like:

```
[yourname@nodeid ~]$ vncserver

Desktop 'TurboVNC: i16n2:1 (yourname)' started on display nodeid:1

Starting applications specified in /home/u6/yourname/.vnc/xstartup.turbovnc
Log file is /home/u6/yourname/.vnc/nodeid:1.log

```

## Step 4: Start a `ssh` tunnel from your localhost to the HPC

On your localhost (client) start a new terminal window.

Run TurboVNC's `vncviewer` with the following:

```
 . /opt/TurboVNC/bin/vncviewer -via yourname@login.ocelote.hpc.arizona.edu localhost:1
```

This should cause TurboVNC to open on your localhost, using the same display output that started on the remote display, in this case, `nodeid:1`

 
## Step 5: Start X11 (XQuartz) on your localhost and prepare it for HPC tunnel

Open your XQuartz or X11 viewer

Start a terminal and type in the IP address that you got from the HPC `eth0`.

```
host +XX.XXX.XXX.XX
```

If you're successful, it should return:

```
XX.XXX.XXX.XX being added to access control list

```

## Step 6: Connect the tunnel from the HPC to your localhost

Back in the HPC terminal, type in `xterm`

This should open another X11 terminal window back on your localhost

https://docs.hpc.arizona.edu/display/UAHPC/Visualization


## Step 8: Turbo VNC setup
