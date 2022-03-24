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
I started the VMs of Openstack. You might think about using VMware too. 
Create a new project at the [ITCF User Portal](https://info.dkfz-heidelberg.de/itcf/UserPortal/Openstack/Antrag). 
Select an appropriate OpenStack image (i.e. Ubuntu-20.04-LTS-DKFZ). Recommended system settings are: RAM 16GB, vCPU >16, mounted volume >200 GiB. 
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
I am offering you some of my favourite commands: `omero admin diagnostics`, `omero admin restart`, `omero user list`, `omero group list`, `omero fs images`, `omero config get`. 

Finally, to log into the Docker omero-server container, please use:
```
docker exec -ti -u omero-server <container-ID> /opt/omero/server/OMERO.server/bin/omero
```
## **Data Management**
#### **Concept of Groups and Users**
The OME Team introduces its own concept of user, groups and permission systems. It is nicely discribed in [Burel et al. 2015](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4602067/pdf/335_2015_Article_9587.pdf) and written down in [docs.openmicroscopy.org] (https://docs.openmicroscopy.org/omero/5.6.3/sysadmins/server-permissions.html).
When communicating with the server, the OS users and OMERO users must be distinguished.


#### **Data loading into the OMERO instance**
There are two ways how you can enrich your OMERO.Server with data. The images might be either stored on the OMERO.server, or linked to it. 

###### **Classical import**

The 'classical way' is to copy your data onto the server's storage space if enough volume is mounted to your server. Navigate to the directory  with stored data and initialised the import from the omero.cli. 
```
omero import <directory/file> -T Dataset:name:"<name>"
```

###### **In-place import**
The preferred way is to create soft/hard links to the stored files. You need the [write access](https://docs.openmicroscopy.org/omero/5.6.3/sysadmins/in-place-import.html) to the _/OMERO/ManagedRepository_ on the OMERO.server.
The mask (umask) must be set to 002. 
It is recommended that you create the role "in-place importer" with [restricted admin rights](https://docs.openmicroscopy.org/omero/5.6.3/sysadmins/restricted-admins.html) within the desired group of users. 

The omero syntax within the omero.cli would be: 
```
DID=$(omero obj new Dataset name=new-directory)
omero import -d $DID -transfer=ln_s <directory/file>
```
 

The in-place import must be done on the OMERO server. I the OMERO role 'importer' would own the. data in the omero.web.
```
docker exec -ti -u omero-server <container-ID> /opt/omero/server/OMERO.server/bin/omero import -s importer@localhost /PATH/
```

Our data are internally stored at: @bsub01.lsf.dkfz.de: _/omics/odcf/analysis/OE0606_projects/pancancer_histopathology/data/_. )

Each import creates on the server new directories in _/OMERO/ManagedRepository/_. I checked the if new fiels were linked by listing out the directory content and comparing the size. The size of a symlink is about 4.0 kB, one image can be >1 GB large.  

In case if needed, consider raising an issue on the [Image Forum](https://forum.image.sc/), such as [Docker and in-place import](https://forum.image.sc/t/docker-image-for-in-place-import/64743/2).




## **Maintenance of OMERO.server**
#### **The downtime of VM**
Yes, it can happen. Nevertheless, my two OpenStack instances has been stable for six weeks, the institutional one for four months.

#### **The downtime of Docker containers**
The Docker daemon might accidentally disappear, what causes the breakdown of the containers. You can [live-restore](https://docs.docker.com/config/containers/live-restore/) the containers by restarting them.

#### **Floating IPs**
Each OpenStack VM instance has allocated a unique floating IP. In case of a shutdown, the floating IP can be transferred between the lost and newly created VM. The user shall reconnect to the service without noticing any change. 
Each floating IP also has a registered hostname on the nameserver, in the form vm-aaa-bbb.cloud.dkfz-heidelberg.de, where aaa and bbb are the 3rd and 4th Octet of the IP-Address. You can request custom DNS-Aliases for a Floating IP in the Zone cloud-app.dkfz.de (eg.: my-name.cloud-app.dkfz.de).

#### **Backup**
Once you tuned fine your docker images, you shall keep a copy of two directories: the server data directory /OMERO, and the postgress directory /var/lib/postgresql/data. 

Docker creates automatic copies of the containers' content at the local machine in the directory _/var/lib/docker/_,  _var/lib/docker/volumes/docker-example-omero_omero/_data/ManagedRepository/_ resp. The directory size might rise infinitively if you keep old docker volumes or images. You can clean up the unused Docker volumes and images by:
```
docker system prune
```
or step-wise
```
docker image prune -a
docker container ps -a
docker container prune
docker network prune
```

## **Postgres Database**
#### **Useful commands**
The OMERO server requires a connection to the postgres database. It is automatically setup when docker-compose image is launched.   

```
docker exec -it -u postgres <container-ID> /bin/bash
```
password: postgres
```
psql -U omero
```
You can get the description of tables, groups, views, schemas by: `\h`, `\d`, `\dg`, `\dt`, `\du`, `\dv`, `\copy [FILE]`. 

I liked to query the database with: `\d annotation;` and `select id, discriminator, ns, textValue, file from annotation;`. 
For more details, please refer to the [postgres docs](https://www.postgresql.org/docs/current/index.html).



## **OMERO for external collaboration**
The access of external parties to internally stored data is an open question.  The OpenStack instances are available for internal users as default.  
An another option could be to install the server in the VMs of VMware. DKFZ should be able to provide VMware's VMs to you, please liaise with ITCF.  

## **Annotations** 
The annotations are stored in the postgres database. 
The images might be annonated using [QuPath](https://omero-guides.readthedocs.io/en/latest/qupath/docs/qupath.html#save-detection-rois-using-ome-omero-roitool), a desktop program developed for digital pathology. 
Look for comments at [forum.image.sc](https://forum.image.sc/t/roi-annotation-format-for-omero/64630/8) and the package [ezomero](https://github.com/TheJacksonLaboratory/ezomero).

## **OME Docs**
The golden resource for all information about OMERO services is [docs.openmicroscopy.org](https://docs.openmicroscopy.org/omero/5.6.3/sysadmins/unix/server-installation.html). The docs.openmicroscopy.org was established and has been maintained by the OME Team. If you get lost there, don't panic, I did too. 
[The OME Guide](https://omero-guides.readthedocs.io/en/latest/index.html) serves as a cookbook for using the OMERO CLI and omero.web graphical interface. A lot of useful developers' notes are hidden in the README.md files, my favourite was <omero.server-docker-container>/opt/setup/roles/ome.omero_server/README.md.     

## **Image.forum.sc**
The Image Forum offers lots of hints with known OMERO errors. You catch here the people from OME Team, namely omero software architect Josh Moore, or developers Sebastien Besson and Petr Walcyzsko.