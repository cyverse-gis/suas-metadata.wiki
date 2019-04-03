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
