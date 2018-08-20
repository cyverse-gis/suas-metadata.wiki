# Setting up VirtualGL and TurboVNC 

To connect a desktop visualization to the GPU instances running on the HPC we need to set up a couple of programs on our localhost (client) machines first.

[VirtualGL](https://virtualgl.org) is an open source toolkit that gives any Unix or Linux remote display software the ability to run OpenGL applications with full 3D hardware acceleration. VirtualGL is run on both the server and client for sending the display over the internet.

[TurboVNC](https://turbovnc.org/) is tuned to provide peak performance for 3D and video workloads.

## Install VirtualGL and TurboVNC

https://www.vscentrum.be/client/multiplatform/turbovnc

https://virtualgl.org/

[Ubuntu installation instructions](https://gist.github.com/cyberang3l/422a77a47bdc15a0824d5cca47e64ba2)

[VirtualGL use on Ubuntu](https://github.com/aancel/admin/wiki/VirtualGL-on-Ubuntu)

Download the following packages for the server:
* The .deb package for VirtualGL on [sourceforge](http://sourceforge.net/projects/virtualgl/files/)
* The .deb package for TurboVNC on [sourceforge](http://sourceforge.net/projects/turbovnc/files/)

# Connecting the Remote Desktop setup for Mac OS X or Ubuntu Linux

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

## Step 3a: Run with a Singularity Container

We have built a [Singularity container](https://github.com/tyson-swetnam/turbovnc-singularity) using NVIDIA's container runtime with Singularity v2.6.0 which introduced the `--nv` flag for NVIDIA. 

By launching a virtual Xfce 4 desktop you can workin Photoscan on a GPU node. 

```
module load singularity
singularity pull -name turbovnc-ubuntu16.simg shub://tyson-swetnam/turbovnc-singularity
singularity run --nv turbovnc-ubuntu16.simg 
```

**NOTE** You can `ssh` directly to the GPU node by using the `ssh -X <userid>@<nodeid>.ocelote.hpc.arizona.edu` where <nodeid> is a five or six character id, e.g. `i16n2`

## Step 3b: Start VirtualGL directly on the worker node

Start VirtualGL on the GPU node (server). 

```
vncserver
```

The output should look something like this:

```
[yourname@nodeid ~]$ vncserver

Desktop 'TurboVNC: <nodeid>:1 (yourname)' started on display <nodeid>:1

Starting applications specified in /home/u6/yourname/.vnc/xstartup.turbovnc
Log file is /home/u6/yourname/.vnc/<nodeid>:1.log
```

## Step 4: Start a `ssh` tunnel from your localhost to the HPC

On your localhost (client) start a new terminal window.

Run TurboVNC's `vncviewer` with the following:

```
 /opt/TurboVNC/bin/vncviewer -via <username>@<nodeid##>.ocelote.hpc.arizona.edu

```

This should cause TurboVNC to open on your localhost, using the same display output that started on the remote display, in this case, `nodeid:1`, you can also use `localhost:1` where `1` is the port that `vncserver` was launched from.
 
## Step 5: Configure the Server

## Editing `~/.vnc/xstartup`

To run remotely, Photoscan must be run in the TurboVNC window. First we need to configure the TurboVNC such that it starts a remote terminal for us to run the application. We're going to modify the `xstartup` file in the hidden `.vnc` folder

With your favorite editor, `sudo vi  ~/.vnc/xstartup` or `sudo nano ~/.vnc/xstartup`

The content of `xstartup` should be as below:

```
#!/bin/sh
# Uncomment the following two lines for normal desktop:
# unset SESSION_MANAGER
# exec /etc/X11/xinit/xinitrc

[ -x /etc/vnc/xstartup ] && exec /etc/vnc/xstartup
[ -r $HOME/.Xresources ] && xrdb $HOME/.Xresources
xsetroot -solid grey
vncconfig -iconic &
twm &
x-terminal-emulator -geometry 80x24+10+10 -ls -title "$VNCDESKTOP Desktop" &
x-window-manager &
```

or 

**THIS SOLUTION WORKS ON MY LOCAL BOX**

```
#!/bin/sh

[ -r /etc/sysconfig/i18n ] && . /etc/sysconfig/i18n
export LANG
export SYSFONT
vncconfig -iconic &
# unset SESSION_MANAGER
unset DBUS_SESSION_BUS_ADDRESS
OS=`uname -s`
if [ $OS = 'Linux' ]; then
case "$WINDOWMANAGER" in
*gnome*)
if [ -e /etc/SuSE-release ]; then
PATH=$PATH:/opt/gnome/bin
export PATH
fi
;;
esac
fi
[ -r $HOME/.Xresources ] && xrdb $HOME/.Xresources
xsetroot -solid grey
xterm -geometry 80x24+10+10 -ls -title "$VNCDESKTOP Desktop" &
startxfce4 &
```

Once the `xstartup` is configured we will launch TurboVNC on our localhost

Before launching Photoscan note the display number of the current node on hpc using this command:

```
echo $DISPLAY
localhost:50.0
```

In the above example it is `localhost:50.0`. Using that while launching the `photoscan.sh` application with the following command:

```
vglrun -d localhost:50.0 photoscan.sh
```

**NOTE: It is also a good idea to test your `vgl` environment.**

For doing so use the following commands:

```
vglrun -d localhost:10.0 glxgears
```

The above command should pop up another window with gears!

## Step 6: start Photoscan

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