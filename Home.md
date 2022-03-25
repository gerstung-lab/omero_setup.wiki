# OMERO SETUP
OMERO is a general, fairly colloquial and universally-used term for an imaging platform. The [OMERO initiative](https://www.openmicroscopy.org/index.html) traces back to 2008, the era of first 'big data' solutions. OMERO addresses the problematics of visualisation of large images. The OMERO.server performs well when handling images of 160 different data formats and sizes of 1-100 GB, when communicating with a few-petabytes database, or when providing an access to images for hundreds of users.  

## Architecture design at DKFZ

### Internal vs. external users
There has been on ongoing discussion how to enable to external users the access to DKFZ-internally stored data.
I incline to the solution that the group's needs shall be satisfied by installing two OMERO servers. One server (let's call it 'omero-dev') shall be used for the group only. It shall be installed in an OpenStack VM under the DKFZ's VPN and be interlinked with all group's data. 
The second server, 'omero-external', could be installed either in Openstack or VMware VMs. It shall be set behind the firewall. The implementation of the external server hasn't been brought to agreement with ITCF yet. Please liaise with Claudia Galuschka (Manager of ITCF) and Christian Schmidt (coordinator of German-wide OMERO projects).   

## OMERO installations
The guide describes how to install OMERO in OpenStack VMs provided by DKFZ. It is not meant to be transferable to other environments. 


### Prerequisites
Create a new project in the [ITCF User Portal](https://info.dkfz-heidelberg.de/itcf/UserPortal/Openstack/Antrag). 
Select an appropriate OpenStack image (i.e. Ubuntu-20.04-LTS-DKFZ) with recommended system settings: RAM 16GB, vCPU >16, mounted volume >200 GiB. 
The version OMERO 5.6.3 (as of 14.3.2022) should be considered. 


The installation was accomplished using [docker-example-omero](https://github.com/ome/docker-example-omero) written by Josh Moore from the [OME Team](https://www.openmicroscopy.org/teams/). 

The _docker-compose_ image includes three other images: 
* omero-server,
* postgres database,
* omero-web.

 
OMERO.server is listening on the standard OMERO ports 4063 and 4064. OMERO.web is listening on the port 4080 (http://localhost:4080/).
Log in as user `root` with the password `omero`. The initial password can be changed in _docker-compose.yml_.

Before starting the service, additional environmental variables might be defined in _filename.env_ stored under _docker-example-omero/_. 

The installation itself is straightforward. Nevertheless, custom adjustments might be needed to make all functionalities available. 


## **OMERO Administration**
#### **Communication with OMERO**
Three interfaces are offered by the OME Team to administrate OMERO services. 
The OMERO.server can be access (i) by logging into the docker container, (ii) login to the server from the omero.cli, (iii) administrating data, users and group management via OMERO.web. When communicating with the server, the OS users and OMERO users must be distinguished.

#### **Login to the OMERO.server docker container**
You can manipulate the OMERO.server settings directly on the server. 
```
docker exec -it -u root <omero.server-container-id> /bin/bash
```
You might need to check the user mask, with the command `umask`, or the variable 'omero_server_datadir_managedrepo_mode' in the config file _/opt/setup/roles/ome.omero_server/defaults/main.yml_. If you are in brutal mood, you can delete images or their symlinks in the _/OMERO/ManagedRepository/user_ folder.  

#### **Login to the OMERO.server using the OMERO.cli**
OME Team provides a  a client 'command line interface' with specific `omero` commands. The command line shall be installed in a virtual environment:
```
conda create -n new-env -c ome python=3.6 zeroc-ice36-python omero-py
conda activate new-env
```
  
Specifically for the DKFZ cluster, I installed OMERO.cli on the worker node bsub01.lsf.dkfz.de as:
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
The OMERO.web graphical interface enables to manage data, group and users permissions ([The OME Guide](https://omero-guides.readthedocs.io/en/latest/introduction/docs/group-user-management.html)). The adjustments made OMERO.web are visible in the client OMERO.cli. 
I am offering you some of my favourite commands: `omero admin diagnostics`, `omero admin restart`, `omero user list`, `omero group list`, `omero fs images`, `omero config get`. 

To log into the Docker omero-server container, please use:
```
docker exec -ti -u omero-server <container-ID> /opt/omero/server/OMERO.server/bin/omero
```


## **Data Management**
#### **Concept of Groups and Users**
The OME Team introduces its own concept of user, groups and permission systems. It is nicely described in [Burel et al. 2015](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4602067/pdf/335_2015_Article_9587.pdf) and written down in [docs.openmicroscopy.org](https://docs.openmicroscopy.org/omero/5.6.3/sysadmins/server-permissions.html).


#### **Data loading into the OMERO instance**
You can enrich your OMERO.server with data with copying and storing the images on the OMERO.server, or creating symlinks to them. 

###### **Classical import**

The 'classical way' is to copy your data onto the server's storage space if enough volume is mounted to your server. Navigate to the directory  with stored data and initialised the import from the omero.cli. 
```
omero import <directory/file> -T Dataset:name:"<name>"
```

###### **In-place import**
The preferred way is to create soft/hard links to the stored files. You need the [write access](https://docs.openmicroscopy.org/omero/5.6.3/sysadmins/in-place-import.html) to the _/OMERO/ManagedRepository_ on the OMERO.server.
The mask (umask) must be set to 002. 
It is recommended that you create the role "in-place importer" with [restricted admin rights](https://docs.openmicroscopy.org/omero/5.6.3/sysadmins/restricted-admins.html) within the desired group of users. 

The omero syntax of omero.cli would be: 
```
DID=$(omero obj new Dataset name=new-directory)
omero import -d $DID -transfer=ln_s <directory/file>
```
 
The in-place import must be initiated from the OMERO.server. Here, the OS-user 'omero-server' logs into the Docker container and the OMERO role 'importer' would import the data for himself. 
```
docker exec -ti -u omero-server <container-ID> /opt/omero/server/OMERO.server/bin/omero import -s importer@localhost /PATH/
```

Our data of interest are internally stored at: dfkz-user@bsub01.lsf.dkfz.de: _/omics/odcf/analysis/OE0606_projects/pancancer_histopathology/data/_. If you like to link them, [mount](https://github.com/ome/docker-example-omero/blob/80aeae45bee8e9cef1df18c109de215277e654b9/docker-compose.yml#L31-L32) our internal storage as volume to the Docker container. Please see the discussion on [Image.forum.sc](https://forum.image.sc/t/docker-image-for-in-place-import/64743/7).

Each import creates new directories in the _/OMERO/ManagedRepository/_ folder. A simply check is to list out the content of the directory or  compare the size of created files. The size of a symlink folder is about 4.0 kB, one image can be >1 GB large.  



## **Maintenance of OMERO.server**
#### **The downtime of VM**
Yes, it can happen. Nevertheless, my two OpenStack instances were stable for seven weeks, the institutional one for four months.


#### **The downtime of Docker containers**
The Docker daemon might accidentally disappear, what causes the breakdown of containers. You can [live-restore](https://docs.docker.com/config/containers/live-restore/) them by a restart. The directory tree of an OMERO instance will renew after the restart, not the thumbnails. 


#### **Floating IPs**
Each OpenStack VM gets allocated a unique Floating IP. In case of a shutdown, the Floating IP can be transferred between the lost and newly created VM. A user shall reconnect to the service using the same IP address without noticing any change. 
Each Floating IP also has a registered hostname on the nameserver, in the form vm-aaa-bbb.cloud.dkfz-heidelberg.de, where aaa and bbb are the 3rd and 4th Octet of the IP-Address. You can request custom DNS-Aliases for a Floating IP in the Zone cloud-app.dkfz.de (eg.: my-name.cloud-app.dkfz.de).

#### **Backup**
You shall keep a copy of your fine-tuned docker-compose image, the server data directory _/OMERO_, and the postgres directory _/var/lib/postgresql/data_. 

Docker copies automatically the containers' content to the directory _/var/lib/docker/_,  _var/lib/docker/volumes/docker-example-omero_omero/_data/ManagedRepository/_ resp. at the local machine. The size of the directory _/var/lib/docker/_ might rise infinitively. You can clean up the unused Docker volumes and images by:
```
docker system prune
```
or step-wise.
```
docker image prune -a
docker container ps -a
docker container prune
docker network prune
```

## **Postgres Database**
#### **Useful commands**
The OMERO server requires a connection to the postgres database. It is setup automatically when the docker-compose image is launched. 
The database can be found in a separate Docker container (password: postgres).  

```
docker exec -it -u postgres <container-ID> /bin/bash
```
The omero layer is sourced by:
```
psql -U omero
```
You can get the description of tables, groups, views, schemas by: `\h`, `\d`, `\dg`, `\dt`, `\du`, `\dv`. 

I liked to query the database with: `\d annotation;` or `select id, discriminator, ns, textValue, file from annotation;`. 
For more details, please refer to the [postgres docs](https://www.postgresql.org/docs/current/index.html).



## **Annotations in OMERO** 
All annotations / ROIs created in OMERO.web are stored in the postgres database.
Recently, a new packages [ezomero](https://github.com/TheJacksonLaboratory/ezomero) was introduced. [Look it up!](https://forum.image.sc/t/roi-annotation-format-for-omero/64630/8)


## **Annotations in QuPath** 
The program [QuPath](https://omero-guides.readthedocs.io/en/latest/qupath/docs/qupath.html#save-detection-rois-using-ome-omero-roitool) by unexperienced users to annotate the slides. QuPath was developed for digital pathology. It communicates well with the OMERO.server. It can visualise images managed by the OMERO.server given the image urls. 


## **OME Docs**
The golden resource for all information about OMERO services is the manual [docs.openmicroscopy.org](https://docs.openmicroscopy.org/omero/5.6.3/sysadmins/unix/server-installation.html) compiled and maintained by the OME Team. If you get lost there, don't panic, I did too. 
[The OME Guide](https://omero-guides.readthedocs.io/en/latest/index.html) serves as a cookbook for using OMERO.cli and the graphical interface of OMERO.web. Lastly, A lot of useful developers' notes are hidden in the README.md files of the OMERO.server, my favourite was <omero.server-docker-container>/opt/setup/roles/ome.omero_server/README.md.     

## **Image.forum.sc**
The Image Forum offers troubleshooting with known OMERO issues. You can catch there people from the OME Team, namely OMERO software architect Josh Moore, developers Sebastien Besson and Petr Walcyzsko. 