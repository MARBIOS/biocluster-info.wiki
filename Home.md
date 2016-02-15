This page describes the **Marine Bioinformatics Service** at ICM (MARBIOS, aka BioCluster). If you are a new user or want to become one make sure to also read the BioCluster/NewUser documentation.  
##Hardware

###Components

The Marine Bioinformatics platform is organized as follows:

####BioCluster

The BioCluster itself is an IBM iDataPlex cluster that includes:

- 1 head node (responsible for data storage, job queuing, cluster maintenance)  
- 12 compute nodes  

Each node (head + compute) has

- 80GB of main memory (RAM) (one of them with 115GB)  
- 2 CPUs with 6 cores each (incl. multithreading, totaling 24 virtual cores)  

And all compute nodes have 250GB HDD (that shouldn't be visible to the users).

####Biocluster-backup

As its own name indicates this is a backup server (Supermicro 6047R-E1R36N, yeah, that's a lot of meaningless numbers) that currently is keeping a synchronized copy of all the data at Biocluster AND is also providing extra storage for data and analysis.

###Setup

####Storage

Storage at the bioinformatics platform is provided by 2 machines, BioCluster and Biocluster-backup. Disk space is scarce, so it is very important that you get to know how it works to better protect your data. 
 
**Take into account that you are the owner of your original data and that storing them at the bioinformatics platform doesn't mean that you don't have to keep a proper back-up off-site! (or in other words: the administrators of the bioinformatics platform are not responsible for anything that may happen to your data, including but not limited to, hardware failure, human errors like `rm -rf *`, meteorite crashes, etc.**  

####Biocluster

provides some 16 and change Terabytes (TB) of storage, divided in 3 different volumes:  
- ~4.6 TB for the home directories of all users. Mounted at `/home`  
 ~10.0 TB for data storage. Mounted at `/share/data`  
 ~2.0 TB for software, libraries and administration issues. Mounted at `/share/data2`  

####Biocluster-backup

provides 105+ TB divided as follows:  
- ~15 TB to store user's data and public databases for everybody to use. This volume will be backed-up (well, synchronized) each night. Mounted at `/gendata`  
- ~15 TB to be used as free workspace for each user. This volume is synchronized each night. Mounted at `/genwork`  
- ~15 TB of "scratch" (wild-west partition. Do what you want, use as much space as you want, nothing will be backed-up and from time to time the admins may wipe it clean -with a proper warn in the mailing list). Mounted at `/scratch`  
- ~50 TB to back-up all the data at Biocluster (This is a real back-up. See below). Not visible for regular users.  
- ~25 TB to regularly synchronize all the files from `/gendata` and `/genwork`. Note that this is NOT a real back-up, it only serves the purpose of minimizing the extent of human errors. If `Biocluster-backup` gets fried neither files at `/genwork` nor `/gendata` will be saved despite have being synchronized. Not visible for regular users.  

####Technical yadda-yadda
If you wanted to know, the storage at `Biocluster` consists in 12 HDDs, 2 TB each. From those:  
- 6 are in RAID5 (redundancy) with LVM on top (easy resizing and partitioning); The net space is ~9TB and holds `/home` and `/share/data`  
- 4 are also in RAID5 with `LVM`, holding `/share/data2`  
- 2 are in RAID0 (no redundancy); One holds the installation of the cluster frontend. The second one is currently unused - one possibility is to use it to store publicly available data which can be downloaded again if the disc crashes. Another possibility is to use it for backups.  

At Biocluster-backup, the storage consist of 35 HDD of 4 TB each. From those,  
- 16 are in RAID6 (more redundancy) with `LVM`. This volume carries out the `Biocluster` nightly back-up
- 19 are in RAID5 with `LVM`, holding `/gendata` `/genwork` and their nightly synchronization.  

###Resource sharing
####Computational resources
The bioinformatics service is a shared infrastructure. This means that sometimes the computational resources may not be available as one or more users are using them to a full extent. This is a normal situation that we don't see very often here at `Biocluster`, but you should be prepared to wait. The cluster setup allows submitting jobs to a queue in a non-interactive way, so you don't have to be in front of the computer until the computational resources are available in order to start your analysis. The queue manager ([GridEngine]) software keeps the waiting line in order, gives priorities to jobs and fires them when the time comes, always trying to honor a fair share policy. Before submitting any job, please see [BioCluster/Etiquette].  
The computational resources available to users encompass the CPU and the main memory (RAM). This section deals with the setup of the queuing system [GridEngine].  
You can submit your jobs to one (or several) out of four queues: `all.q`, `share.q`, `bigmem.q` and `test.q`. Bear in mimd that `test.q` is the default queue - you have to specify `-q all.q, share.q` on the command line or in your script to submit to a production queue. Otherwise, your job will be subjected to the `test.q` configuration with all its limitations.  
- `all.q` - this is a production queue, that submits jobs to all compute nodes. Only jobs belonging to a project will be accepted by this queue. Runtime of jobs is unlimited (by now). Each project has an assigned proportion of this queue according to the number of users that belong to each group.  
- `share.q` - this is a production queue, that submits jobs to all compute nodes. Runtime of jobs is unlimited (by now). If both `all.q` and `share.q` are specified in your script, your job will be allocated to `share.q` if the project you belong has already used all the computational slots in `all.q` that were assigned to it. The usage rules in `share.q` state that no user may use more than half of the computational slots of the cluster.
- `bigmem.q` - this is a production queue, that submits jobs to node `compute-0-0`. This queue should be specified _ONLY_ when you have really memory-hungry jobs, as `compute-0-0` has 115 GB of RAM (compared to the 80 GB of the rest of nodes). Only jobs belonging to a project will be accepted by this queue and runtime of jobs is unlimited (by now).  
- `test.q` - this is a (surprise) testing queue, that submits to exactly 1 node (12 cores; therefore, no more than 12 jobs can run in parallel - important when testing mpi jobs).  
This queue should be used to test jobs prior to submitting them to the production queue (`all.q`, `share.q`). This queue has priority over the production queues; if the cluster is currently fully utilized by jobs in the production queues, a few of them (depending on the jobs in both queues) will be suspended to allow the test jobs to run. Jobs to the `test.q` are limited to 30 min. (per process) to ensure quick turnover time of tests. Any user can submit to this queue.  

The job priority is determined by project membership and past usage (projects and users will be compensated for low past usage). Operationally, for a hypothetical scenario, this means:  
- If user1 from projectA is the only one using the cluster, she will get 100% of the resources.  
- When user2 from projectA submits a job, he will have to share the cluster (equally) with user1. Initially, user2 will get slightly more than 50% of the resources, to compensate for user1 running her jobs for over a week already.  
- When user3 from projectB submits her jobs, she will get 50% of the cluster and both users from project A (user1, user2) will each get 25%.  

####Storage
A  [disk quota] is implemented for partitions `/home`, `/share/data` and `/share/data2`, with the following rules:  

`/home` 
- A single user cannot take more than 250GB  
- A group (team) cannot take more than 2TB  

`/share/data` 
- A single user cannot take more than 400GB  
- A group (team) cannot take more than 2TB  

`/share/data2`  
- A single user cannot take more than 500GB  

At the moment there's no quota at `/genwork`, `/gensync` nor `/scratch`. This policy is likely going to change in the near future, depending on the usage you make of it. Please, see [BioCluster/Etiquette] again and go [here] to see the up to date quotas.  

####Software
You'd like to know if the program you want to use is available at `Biocluster`. You have several ways to find out. The first one is to take a look to the [always up-to-date software list](http://jazz.cmima.csic.es/trac/wiki/BioCluster/InstalledSoftware). If you don't find it there, you may  
- try typing the first few letters of the application and then use [Tab_completion tab completion](https://en.wikipedia.org/wiki/Command-line_completion) (press TAB twice)  
- check the [Rocks Rolls documentation](http://central6.rocksclusters.org/roll-documentation/). To check which rolls are installed, you can use this:  
`rocks list roll`  
The cluster is using [Rocks](http://www.rocksclusters.org) which has a roll system for installing software. The currently installed rolls are: Area51, Base, Bio, Ganglia, HPC, Java, Kernell, OS, Perl, Python, SGE. Roll documentation can be found [here](http://www.rocksclusters.org/roll-documentation/).  

- Check the `/share/apps` and `/opt` directories

Normally, any software in these directories should already be in your [PATH](http://www.linfo.org/path_env_var.html). However, several versions of the same software may exists and only one might be shown to you. See GridEngine to get examples on how to choose a different software version that is not in your `PATH`.  

##### Installing software

So what happens if your desired piece of software is not installed in the cluster? First of all, double-check it :)

Then if you need that software, the best option is to install it in your `home` directory. This directory is available on all nodes, so your newly installed program will be executed in any of the compute nodes chosen by the [GridEngine][]; you can install software in your `home` and run it from there (usually) without much fuss. This is the preferred method for testing new software.  

Software admins can install applications of general interest in `/share/apps` which will also be available across all nodes. If you think that your app is of general interest for some users in your working group, ask Pablo or Ramiro to install it in `/share/apps`.  

Notice that items in `/share/apps/bin/` will have precedence in your `PATH`, so if you plan on using a different version of an app that is already in `/share/apps/bin/` you'll need to specify the full path in your script.  

#### Configuration
##### Groups

Groups in UNIX systems allow to control who can access and modify shared files and directories. This is absolutely necessary when there's sensitive data involved or when there are valuable data that should be read-only to protect its integrity against human errors. If you are unfamiliar with the UNIX concepts of groups and permissions, have a look at this  [simple explanation](http://www.dummies.com/how-to/content/who-goes-there-understanding-permissions-in-unix.html) (really, do it).

There are currently 3 topic-based groups:  
- bacteria  
- protist  
- networks  
Each user is set to one of those groups, although more topic-based groups may be added in the future. A user can be a member of several groups, granting him/her access to different services and data.  

Additionally, data-based or porject-based groups will be created on demand to provide secure access to sensitive project data.  

To request group membership you can either:  

- write an email to either Ramiro, or Pablo with the name of the group you wish to be a member of and a short explanation why (e.g. "need access to data X")  
- write a [new issue](https://github.com/MARBIOS/biocluster-info/issues/new) with the name of the new group and a brief explanation on why you need this.  

##### Directory organization

Directories shared on all nodes (via [NFS](https://en.wikipedia.org/wiki/Network_File_System))  

- `/home/<your_username>` - your [home directory](http://www.linfo.org/home_directory.html)  
- `/share` - a directory set up specifically for sharing software and data across all nodes. Its sub-directories include:  
  - `/share/apps` - manually installed software  
  - `/share/data` - any project data  
  - `/share/data2` - any project data  
- `/scratch` - a volume for testing or dumping large files. It is not supervised nor backed-up, so use wisely.  
- `/genwork` - a volume where your heavy duty work should go.  
- `/gendata` - a volume where you can find biological databases of common usage, public datasets, your project datasets, etc...  

##### Disk quota

Storage space is (and apparently will always be) a major limitation to a shared resource like Biocluster. We have been forced to apply some [disk quotas](http://en.wikipedia.org/wiki/Disk_quota) to some of the volumes to avoid problems that my arise if some user fills up them.  


|      |`/home` |      |`/share/data`|    |`/share/data2`|   |
|:-----|:-----|----- |:----------|---- |:------------|---- |  
|      |soft   |hard |soft     |hard  |soft    |hard   |  
| user |250GB  |450GB|400GB    |600GB |500GB   |700GB  |
| group |2TB    |2.5TB|2TB      |2.5TB |-       |-      |

The **hard** value CANNOT be exceeded. The **soft** value can be exceeded; in case you exceed your soft quota: you will receive a notification email and you will have 3 days to react (e.g. delete some files, set the correct ownership, talk to the system admin); after this, the soft quota becomes a hard one (and you cannot perform save operations - e.g. save files).  

This documentation presents the current status of the cluster. Configurations and rules might change according to demand, so please subscribe to the biocluster mailing list to get the latest developments.  

