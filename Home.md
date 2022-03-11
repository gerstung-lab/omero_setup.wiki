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

## **Load the data into the OMERO instance**
To visualise the images, you need to store the data on the omero.server or create links to the original data.  

The "classical import" is initialised from the omero.cli on the storage machine. 
I installed the omero.cli on the worker node bsub01.lsf.dkfz.de in the following way:
```
cd /omics/groups/OE0606/internal/hanka
module load anaconda3/2019.07
bash
conda create -n new-env -c ome python=3.6 zeroc-ice36-python omero-py
conda activate new-env
```
...and now you can use the _omero_ commands on the DKFZ's cluster. First, login to the omero.server. The prompt will ask for the Servername (i.e. IP address of the OpenStack VM), username and password. 

```
omero login
```

The 'classical way' is to copy your data into the server. Mind the storage volume of your server.  
```
omero import <directory/file> -T Dataset:name:"<name>"
```

###### **In-place import**
The preferred way is to create soft/hard links to the stored files. You need the [write access](https://docs.openmicroscopy.org/omero/5.6.3/sysadmins/in-place-import.html) to the /OMERO/ManagedRepository on the omero.server.
and setting umask must be set to 002. 

```
DID=$(omero obj new Dataset name=new-directory)
omero import -d $DID -transfer=ln_s <directory/file>
``` 


## **Postgres Database**
###### **Useful commands**

..._work in progress_

 

## **Group and Users Management**
###### **Concept of the Groups**
The OMERO introduces its own user, groups and permission system. 
The permission system in OMERO is designed in [Burel et al. 2015](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4602067/pdf/335_2015_Article_9587.pdf):
Access to a specific image is changed by placing the image in a group with different permissions. In this way, OMERO separates the permissions and access state of the data from the data itself. 
• A user always has unlimited access to his or her data, regardless of the permissions on the Group that holds the data. Permissions only specify how Group members can access and use data owned by other members of a Group. 
• There is no limit to the number of Groups a user can join and no links between data in different Groups.

###### **Concept of the Groups**
A user can be added by two ways. 

The user and groups are visible in the omero shell or omero.web GUI. 


## **Notes**
###### **Changes on the OMERO service**
The OMERO.server can be access (i) by logging into the docker container, (ii) login to the server from the omero.cli, (iii) from the omero.web GUI. Each of the possibilities implies a different set of changes. 

## **Further reading**
In case of any troubleshooting, please follow the golden resource [docs.openmicroscopy.org](https://docs.openmicroscopy.org/omero/5.6.3/sysadmins/unix/server-installation.html). 