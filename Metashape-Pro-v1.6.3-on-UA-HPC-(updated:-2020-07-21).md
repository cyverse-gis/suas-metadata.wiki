# Metashape

Recently, Agisoft rebranded Photoscan as Metashape (current v1.6.3).

This newer version does not run on Centos 6.x systems, which is what Ocelote is currently running on.

Even newer containers built from Ubuntu 18+ or Centos 7.x will not run on the older Centos kernel.

To get around this, I've built a private Docker repo with Metashape-Pro v.1.6.3, the Python API, and my license keys (which is why the repo must be private). 

```
ssh $USER@hpc.arizona.edu
#select puma, ocelote, or elgato
ocelote 
```

For Ocelote:

```
#Request GPU interactive node (with display)
qsub -X -I -N metashape-singularity -m bea -W group_list=tswetnam -q standard -l select=1:ncpus=28:mem=224gb:ngpus=1 -l cput=672:0:0 -l walltime=24:0:0
```

For El Gato:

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
module load cuda10
```

I can then run Metashape using Singularity expressions:

```
singularity exec metashape.sif /opt/metashape-pro/metashape.sh --server --dispatch ${HOSTNAME}.ocelote.hpc.arizona.edu --control ${HOSTNAME}.ocelote.hpc.arizona.edu --root /xdisk/$USER
```

Start Singularity as a worker node on the HPC

```
singularity exec metashape.sif /opt/metashape-pro/metashape.sh --node --dispatch <host-server> --capability any --cpu_enable 1 --gpu_mask 1 --root /xdisk/$USER --platform offscreen
```
