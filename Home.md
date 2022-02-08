# OMERO SETUP

## OMERO installation 
This guide describes how to install the OMERO server in the OpenStack VMs provided by DKFZ. The image Ubuntu-20.04-LTS-DKFZ was used (current system settings: RAM 16GB, VCPU 4, disk space 20GB, mounted volume 100 GiB). 

The installation was accomplished using the composed docker image [docker-example-omero](https://github.com/ome/docker-example-omero) written by Sebastien Besson from the [OME Team](https://www.openmicroscopy.org/teams/). 

The _docker-compose_ includes three images: 
* omero-server,
* postgres,
* omero-web.

The installation itself is straightforward. Nevertherless, series of custom adjustments are needed to make the omero server running. 

###### **Setting the environmental variables**

Please run the following commands in the Docker container _omero-server_.

Location of the OMERO.server:
```
export OMERODIR=/opt/omero/server/OMERO.server
````

To initiate the 'omero' command:
```
OMERO_VENV=/opt/omero/server/venv3
export PATH=$PATH:$OMERO_VENV/bin/
````

###### **Further reading**
In case of any troubleshooting, please follow the golden resource [docs.openmicroscopy.org](https://docs.openmicroscopy.org/omero/5.6.3/sysadmins/unix/server-installation.html). 