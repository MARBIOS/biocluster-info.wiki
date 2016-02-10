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
- try typing the first few letters of the application and then use [wikipedia:Tab_completion tab completion] (press TAB twice)  
- check the [Rocks Rolls documentation](http://central6.rocksclusters.org/roll-documentation/). To check which rolls are installed, you can use this:  
`rocks list roll`  
The cluster is using [Rocks](http://www.rocksclusters.org) which has a roll system for installing software. The currently installed rolls are: Area51, Base, Bio, Ganglia, HPC, Java, Kernell, OS, Perl, Python, SGE. Roll documentation can be found [here](http://www.rocksclusters.org/roll-documentation/).  

- Check the `/share/apps` and `/opt` directories

Normally, any software in these directories should already be in your [wikipedia:PATH_(variable) PATH]. However, several versions of the same software may exists and only one might be shown to you. See GridEngine to get examples on how to choose a different software version that is not in your `PATH`.