# OMERO SETUP
OMERO is a general, fairly colloquial and universally-used term for an imaging platform. The [OMERO initiative](https://www.openmicroscopy.org/index.html) emerged in the era of 'big data'. It traces back to 2008. It adopted a call after a reliable tool for visualisation of large images. The OMERO.server performs well when visualising images of 160 different data formats and sizes of 1-100 GB, when communicating with a few-petabytes database, or providing an access to images for hundreds of users.  

## Architecture design at DKFZ
_work in progress - paste here a diagram from Lucidchart_
### Internal vs. external users
It is an open question, how to grant the access to image database for external users. This discussion burns in the OMERO community. 
I incline to the solution that two servers shall be installed for the group's needs, one under the DKFZ's VPN and one behind the firewall. The implementation must be supervised by Claudia Galuschka (ITCF) and coordinated by Christian Schmidt.   

## OMERO installations
The guide describes how to install OMERO in OpenStack VMs provided by DKFZ. It is not meant to be transferable to other environments. 


### Prerequisites
The OpenStack image Ubuntu-20.04-LTS-DKFZ was used. Recommended system settings are: RAM 16GB, vCPU >16, mounted volume >200 GiB. 
The version OMERO 5.6.3 (as of 14.3.2022) should be considered. 

The installation was accomplished using the composed docker image [docker-example-omero](https://github.com/ome/docker-example-omero) written by Sebastien Besson from the [OME Team](https://www.openmicroscopy.org/teams/). 

The _docker-compose_ image includes three other images: 
* omero-server,
* postgres database,
* omero-web.

Before starting the service, additional environmental variables might be defined in _filename.env_ stored under _docker-example-omero/_. 
 
OMERO.server is listening on the standard OMERO ports 4063 and 4064. OMERO.web is listening on the port 4080 (http://localhost:4080/).
Log in as user `root` with the password `omero`. The initial password can be changed in _docker-compose.yml_.

The installation itself is straightforward. Nevertheless, custom adjustments might be needed to make all functionalities available. 


## **OMERO Administration**
#### **Communication with OMERO**
Basically, three possibilities are offered to administrate OMERO services. 
The OMERO.server can be access (i) by logging into the docker container, (ii) login to the server from the omero.cli. 
Next, (iii) the data, users and group management can be administrated through GUI of OMERO.web. Each use case implies a different approach. 

#### **Login to the OMERO.server docker container**
You can manipulate the OMERO.server settings directly on the server. 
```
docker exec -it -u root <omero.server-container-id> /bin/bash
```
You might need to check the user mask, with the command `umask`, or the variable 'omero_server_datadir_managedrepo_mode' in the config file _/opt/setup/roles/ome.omero_server/defaults/main.yml_. 

#### **Login to the OMERO.server using the OMERO.cli**
OME Team provides a command line interface as a client with specific `omero` commands . The command line shall be installed in a virtual environment:
```
conda create -n new-env -c ome python=3.6 zeroc-ice36-python omero-py
conda activate new-env
```
  
Specifically, in the DKFZ cluster, on the worker node bsub01.lsf.dkfz.de, I installed the OMERO.cli as:
```
cd /omics/groups/OE0606/internal/hanka
module load anaconda3/2019.07
bash
conda create -n new-env -c ome python=3.6 zeroc-ice36-python omero-py
conda activate new-env
```
Login command executed in the OMERO shell:
```
omero [ -u | -g | -w ] [ user | group | password ]  login
```
The prompt will ask for the Servername (i.e. IP address of the OpenStack VM), username and password. 

#### **OMERO.web as an administration tool**
The OMERO.web graphical interface enables to manage the data, group and users permissions ([The OME Guide](https://omero-guides.readthedocs.io/en/latest/introduction/docs/group-user-management.html)). The adjustments made OMERO.web are visible in the client OMERO.cli. 

## **Data Management**
To visualise the images, you need to store the data on the omero.server or create links to the original data.  
#### **Data loading into the OMERO instance**
###### **Classical import**

The "classical import" is initialised from the omero.cli on the storage machine. 
The 'classical way' is to copy your data into the server. Mind the storage volume of your server.  
```
omero import <directory/file> -T Dataset:name:"<name>"
```

###### **In-place import**
The preferred way is to create soft/hard links to the stored files. You need the [write access](https://docs.openmicroscopy.org/omero/5.6.3/sysadmins/in-place-import.html) to the /OMERO/ManagedRepository on the OMERO.server.
and setting umask must be set to 002. 
It is recommended that you create the role "in-place importer" with [restricted admin rights](https://docs.openmicroscopy.org/omero/5.6.3/sysadmins/restricted-admins.html). 

Navigate to the your data storage (@bsub01.lsf.dkfz.de: /omics/odcf/analysis/OE0606_projects/pancancer_histopathology/data/), initiate the omero CLI, log in as <importer>, define a new dataset and link your images with the server. 
```
DID=$(omero obj new Dataset name=new-directory)
omero import -d $DID -transfer=ln_s <directory/file>
``` 
Honestly, I was not able to set going the in-place import with current Docker container and adjusted settings. I consider to raise an issue on the [Image Forum](https://forum.image.sc/).


## **Postgres Database**
###### **Useful commands**
_work in progress - to name the commands I find useful for the start_

 
## **Group and Users Management**
###### **Concept of the Groups**
_work in progress - an excerpt of the OME concepts_
The OME Team introduces a concept of user, groups and permission systems, as published in [Burel et al. 2015](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4602067/pdf/335_2015_Article_9587.pdf) and written down in [docs.openmicroscopy.org] (https://docs.openmicroscopy.org/omero/5.6.3/sysadmins/server-permissions.html).


## **The Maintenance of the OMERO.server**
###### **The downtime of VM**
Yes, it can happen. Nevertheless, my two OpenStack instances kept stable for six weeks, the institutional one for four months.

###### **Floating IPs**
To reach Instances from within the DKFZ Network (also works with VPN) they may have an IP from the following Range assigned: 10.128.128.0/20
Each floating IP also has a registered hostname on the nameserver, in the form vm-aaa-bbb.cloud.dkfz-heidelberg.de. Where aaa and bbb are the 3rd and 4th Octet of the IP-Address.
In case of a VM shuts down, create a new one and allocate to it the same floating IP. The user shall be able to reconnect to it.    
You can request custom DNS-Aliases for a Floating IP in the Zone cloud-app.dkfz.de (eg.: my-name.cloud-app.dkfz.de). We also support wildcards Domains (*.my-name.cloud-app.dkfz.de). 

###### **Updates**
For the updates, keep your custom settings in the file xxx.omero.  

###### **Backup**
Once you tuned fine your docker images, you shall keep a copy of two directories: the server data directory /OMERO, and the postgress directory...
In my VM, I found them as: 
The docker creates a 'local' copy in the directory /var/lib/postgresql/data.
(Docker keeps the copies of volumes here. If you wonder, why the size considerably grows, you might find useful the command...)

## **Annotations** 
_work in progress - which format are they stored in?_

## **OME Docs**
The golden resource for all information about OMERO services is [docs.openmicroscopy.org](https://docs.openmicroscopy.org/omero/5.6.3/sysadmins/unix/server-installation.html). The docs.openmicroscopy.org was established and has been maintained by the OME Team. If you get lost there, don't panic, I did too. 
[The OME Guide](https://omero-guides.readthedocs.io/en/latest/index.html) serves as a cookbook for using the OMERO CLI and omero.web graphical interface. A lot of useful developers' notes are hidden in the README.md files, my favourite was <omero.server-docker-container>/opt/setup/roles/ome.omero_server/README.md.     

## **Image.forum.sc**
The Image Forum offers lots of hints with known OMERO errors. You catch here the people from OME Team, namely omero software architect Josh Moore, or developers Sebastien Besson and Petr Walcyzsko.