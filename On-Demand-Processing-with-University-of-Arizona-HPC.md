# HPC On Demand

The University of Arizona has an [On Demand](https://docs.hpc.arizona.edu/display/UAHPC/Quick+Start) feature for requesting nodes and starting Jupyter Notebooks.

## Batch processing 

To run very large jobs, I want to submit each process step to a different node on the HPC. This requires a specific job submission `.sh` file or system `qsub` command.

`group_id` is your HPC group.

```
qsub -X -I -N photoscan-worker-node-1 -m bea -W group_list=group_id -q windfall -l select=1:ncpus=28:mem=188gb:ngpus=1 -l cput=280:0:0 -l walltime=24:0:0
```

```
qsub -I -N photoscan-server -m bea -W group_list=group_id -q standard -l select=1:ncpus=2:mem=16gb -l cput=48:0:0 -l walltime=24:0:0
```

## Photoscan Server

`node-id` is the ID of the small node running a server, it does not require a GPU.

```
module load photoscan-pro
photoscan.sh --server --dispatch node-id.ocelote.hpc.arizona.edu --control node-id.ocelote.hpc.arizona.edu
```

## Photoscan Nodes

Point the worker nodes back to the server `node-id`

Enable a GPU node for both CPU and GPU processing:

```
module load photoscan-pro
photoscan.sh --node --dispatch node-id.ocelote.hpc.arizona.edu --capability any --cpu_enable 1 --gpu_mask 1 --root /xdisk/username
```
