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

# Remote Desktop setup for Mac OS X or Ubuntu Linux

## Step 1: Establish your VPN to UA HPC

Using a Cisco Security Client or other VPN, connect to `vpn.hpc.arizona.edu`

After your connection is made, open a terminal window.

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
module load photoscan-pro/1/1.4.3 
```

**NOTE** You can `ssh` to the GPU node by using the `ssh -X <userid>@<nodeid>.ocelote.hpc.arizona.edu` where <nodeid> is a five or six character id, e.g. `i16n2`

## Step 3: Start a VirtualGL server

Start VirtualGL on the GPU node (server). 

```
vncserver
```

The output should look something like this:

```
[yourname@nodeid ~]$ vncserver -geometry 1920x1080 

Desktop 'TurboVNC: <nodeid>:1 (yourname)' started on display <nodeid>:1

Starting applications specified in /home/u6/yourname/.vnc/xstartup.turbovnc
Log file is /home/u6/yourname/.vnc/<nodeid>:1.log

```

## Step 4: Start a `ssh` tunnel from your localhost to the HPC

On your localhost (client) start a new terminal window.

Run TurboVNC's `vncviewer` with the following:

```
 /opt/TurboVNC/bin/vncviewer -via <username>@<nodeid##>.ocelote.hpc.arizona.edu localhost:1

```

This should cause TurboVNC to open on your localhost, using the same display output that started on the remote display, in this case, `nodeid:1`
 
## Step 5: Start your program on the Server

Either in the same terminal you started `vncserver` or a new terminal on the same GPU node

```
vglrun -c 0 photoscan.sh
```
## Running the photoscan application

Since the VGL application such as Agisoft Photoscan needs to run in the VNCServer window, we need to configure the TurboVNC such that it starts a remote terminal for us to run the application. We would have to edit this particular script using our favorite editor: `sudo vi  ~/.vnc/xstartup` or `sudo nano ~/.vnc/xstartup`

The contents of `xstartup` should be edited as below:

```
#!/bin/sh

# Uncomment the following two lines for normal desktop:
# unset SESSION_MANAGER
# exec /etc/X11/xinit/xinitrc

[ -x /etc/vnc/xstartup ] && exec /etc/vnc/xstartup
[ -r $HOME/.Xresources ] && xrdb $HOME/.Xresources
xsetroot -solid grey
vncconfig -iconic &
/usr/bin/xterm -geometry 80x24+10+10 -ls -title "xterm" &   

/usr/bin/xterm -geometry 80x24+200+200 -ls -T "xterm" &   

twm &
```

Once the TurboVnc is configured correctly, we can see a terminal where we can launch our opengl application. Before launching we have to note the display number of the current node on hpc using this command:

```
echo $DISPLAY
localhost:10.0
```

In the above example it is `localhost:10.0`. Using that while launching the `photoscan.sh` application with the following command:

```
vglrun -d localhost:10.0 photoscan.sh
```

**NOTE: It is also a good idea to test if your `vgl` environment is clean by testing sample applications, before launching the photoscan application.**

For doing so use the following commands:

```
vglrun -d :10.0 glxgears
```

The above command should pop up another window with gears!

[UA HPC Visualization](https://docs.hpc.arizona.edu/display/UAHPC/Visualization)