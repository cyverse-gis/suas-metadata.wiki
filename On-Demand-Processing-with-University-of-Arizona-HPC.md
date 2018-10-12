# HPC On Demand

The University of Arizona has an [On Demand](https://ood.hpc.arizona.edu/) feature for requesting nodes and starting Jupyter Notebooks.

[HPC Manual](https://docs.hpc.arizona.edu/display/UAHPC/Quick+Start) 

## Desktop

On Demand now offers a noVNC desktop, but the OpenGL integration with VirtualGL has not been set up.

## Terminal

You can use the Ocelote terminal from the browser tab - this is one way to submit job requests, but be careful as the browser tab may become locked doing the Photoscan processing. 

## Job requests

You can use some of the pre-written scripts I've created for running the `--server` and worker `--node` which are in this [Github Repository]()

## Photoscan Network Server

To run large jobs, you want to submit each process step to a different GPU or CPU node on the HPC. 

This requires a specific job submission `.pbs` file and `qsub` command.

```
qsub ocelote_photoscan_server.pbs
```

You can submit jobs using a single line command, like this one below for launching the Photoscan Network Server

`group_id` is your HPC group:

```
qsub -X -I -N photoscan-worker-node-1 -m bea -W group_list=group_id -q standard -l select=1:ncpus=2:mem=16gb -l cput=48:0:0 -l walltime=24:0:0
```

```
qsub -I -N photoscan-server -m bea -W group_list=group_id -q standard -l select=1:ncpus=2:mem=16gb -l cput=48:0:0 -l walltime=24:0:0 -l place=pack:shared

```
`node-id` is the ID of the name of the node running the server, e.g. `i15n0`, `uanetid` is your nusername space in the `/xdisk`. Also, the Photoscan Network server does not require a GPU.

```
module load photoscan-pro/1/1.4.3
photoscan.sh --server --dispatch <node-id>.ocelote.hpc.arizona.edu --control <node-id>.ocelote.hpc.arizona.edu --root /xdisk/<uanetid>
```

## GPU Nodes

Enable a GPU node for both CPU and GPU processing:

```
 qsub -X -I -N photoscan-worker-node-1 -m bea -W group_list=group_id -q windfall -l select=1:ncpus=28:mem=188gb:ngpus=1 -l cput=280:0:0 -l walltime=24:0:0
```

```
module load photoscan-pro
photoscan.sh --node --dispatch node-id.ocelote.hpc.arizona.edu --capability any --cpu_enable 1 --gpu_mask 1 --root /xdisk/username
```
