# Set up Remote Desktop connection (Linux)

We can connect virtual desktops to GPU enabled virtual machines (VM) on cloud or remote servers.

[VirtualGL](https://virtualgl.org) is an open source toolkit that gives any Unix or Linux remote display software the ability to run OpenGL applications with full 3D hardware acceleration. Acceleration is useful for working with large point clouds or any type of 3D rendering on the remote server of VM. 

[TurboVNC](https://turbovnc.org/) is tuned to provide peak performance for 3D and video workloads.

[Xpra](https://xpra.org/) is an open-source multi-platform persistent remote display server and client for forwarding applications and desktop screens. Xpra can run the remote desktop in your browser, or be used to connect individual X-windows (applications) directly through your local desktop.

# Set up a Remote Desktop connection (Mac OS X)

Mac OS X uses true terminals, so an `ssh` connection can be made from Terminal or VS Code.

# Set up Remote Desktop connection (Windows 10) 

Windows 10 requires you to install Ubuntu Subsystem for Linux, or to connect through VS Code. 

# Singularity on HPC


```
module load singularity
singularity pull -name metashape.sif shub://tyson-swetnam/metashape
singularity shell --nv metashape.sif
```
