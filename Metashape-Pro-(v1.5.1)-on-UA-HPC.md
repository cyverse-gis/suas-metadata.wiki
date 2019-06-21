# Metashape

Recently, Agisoft rebranded Photoscan as Metashape (current v1.5.1).

This newer version does not run on Centos 6.x systems, which is what Ocelote is currently running on.

Even newer containers built from Ubuntu 18+ or Centos 7.x will not run on the older Centos kernel.

To get around this, I've built a private Docker repo with Metashape-Pro v.1.5.1, the Python API, and my license keys (this is why the repo must be private). 

To build this container, I first built it in Docker, then pulled it and added the licenses, a few permissions, and VirtualGL.

```
ssh -X $USER@hpc.arizona.edu
ocelote -X
```

```
#Request GPU interactive node (with -X display)
qsub -X -I -N metashape-singularity -m bea -W group_list=tswetnam -q standard -l select=1:ncpus=28:mem=168gb:ngpus=1 -l cput=672:0:0 -l walltime=48:0:0
```

Wait a minute or ten, until the node becomes available.

### Mount the remote disk on the HPC

Before I can process the images, I need to move them over to the HPC `/xdisk/username` directory so that they can be seen and accessed by the HPC  nodes

```
sshfs -o sshfs_debug $USER@filexfer.hpc.arizona.edu:/xdisk/$USER /xdisk/$USER
```

# Running the container on the HPC

In a terminal window on the HPC, load Singularity

```
module load singularity/3/3.1 

```

I can then run Metashape using Singularity expressions 

Start Singularity as a Server node on the HPC
```
singularity exec metashape.sif /opt/metashape-pro/metashape.sh --server --dispatch ${HOSTNAME}.ocelote.hpc.arizona.edu --control ${HOSTNAME}.ocelote.hpc.arizona.edu --root /xdisk/$USER
```

Start Singularity as a worker node on the HPC

```
singularity exec metashape.sif /opt/metashape-pro/metashape.sh --node --dispatch <host-server> --capability any --cpu_enable 1 --gpu_mask 1 --root /xdisk/$USER
```
