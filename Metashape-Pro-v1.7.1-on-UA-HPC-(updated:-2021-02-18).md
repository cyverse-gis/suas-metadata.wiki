# Metashape

Currently, we are using [v1.7.1](https://www.agisoft.com/downloads/installer/) for Linux and Mac OS X.

We use a floating license which requires the UA VPN or being on the UA campus to access. 

## Start GUI locally

Download Metashape for your OS from the official website.

You will need to add a `server.lic` file in the Metashape installation directory, and create the file with the URL of the license server on UA campus -- contact us for this information.

After you have the `server.lic` license on your local computer and are on the UA network, you should be able to run the program in full mode.

### Starting the Network mode

In Tools > Preferences > Network click the "Enable Network Processing" option. You will need to have a second computer running Metashape in the command line mode, or use your machine as the server.

To run the server with Metashape installation:

```
# use screen or tmux to keep terminal alive if you lose connection
tmux

#start metashape in command line mode as a server
~/metashape-pro/metashape.sh --server --host <your IP address> --root /xdisk --platform offscreen
```

Once the server is running, it will wait for connections to other nodes.

You can run the Metashape Monitor and connect it to your server to monitor it graphically

# Connecting to UA HPC

You must have an account on the HPC.

```
ssh $USER@hpc.arizona.edu
#select puma, ocelote, or elgato
ocelote 
```

For Ocelote with PBS:

```
#Request GPU interactive node (with display)
qsub -X -I -N metashape-singularity -m bea -W group_list=tswetnam -q standard -l select=1:ncpus=28:mem=224gb:ngpus=1 -l cput=672:0:0 -l walltime=24:0:0
```

For El Gato with PBS:

```
#Request GPU interactive node (with display)
qsub -X -I -N metashape-singularity -m bea -W group_list=tswetnam -q standard -l select=1:ncpus=16:mem=224gb:ngpus=1 -l cput=384:0:0 -l walltime=24:0:0
```

Wait a minute, or ten, until the worker node becomes available and your prompt changes to show that you're off the login now and now on the processing node. 

### Mount `/xdisk` remote disk from your server machine to the HPC

Before I can process the images, I need to move them over to the HPC `/xdisk/username` directory so that they can be seen and accessed by the HPC  nodes.

I use a fuse-sshfs mount to do this from my 'server' machine which is controlling the job to the HPC:

```
sshfs -o sshfs_debug $USER@filexfer.hpc.arizona.edu:/xdisk/$USER /xdisk/$USER
```

# Run the container on the HPC

In a terminal window on the HPC, load Singularity

```
module load singularity
module load cuda
```

I can then run Metashape using Singularity expressions:

Running the host from HPC (not suggested)
```
singularity exec -nv metashape.sif /opt/metashape-pro/metashape.sh --server --host ${HOSTNAME} --root /xdisk/$USER
```

Start Singularity as a worker node on the HPC

```
singularity exec -nv metashape.sif /opt/metashape-pro/metashape.sh --node --host <host-server-IP> --capability any --root /xdisk/$USER --platform offscreen
```
