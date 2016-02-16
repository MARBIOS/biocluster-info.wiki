#Starting with BioCluster

Welcome to BioCluster. This page is intended to give you a quick overview of things you need to do or to know in order to have a smooth BioCluster experience. You should also read the [general Marine Bioinformatics Service description](https://github.com/MARBIOS/biocluster-info/wiki).

NOTE: If you are using Linux or Mac you are all set up. If (unfortunately for you) you are under Windows, in order to access BioCluster you'll need to install a `telnet/ssh` emulator like  [console](http://sourceforge.net/projects/console/) or  [PuTTY](http://www.chiark.greenend.org.uk/~sgtatham/putty/) (do some research, I haven't tried any of these but I know people who has had, so I don't endorse them personally). Alternatively, you could create a virtual machine in [virtualbox](http://virtualbox.org/) and install any linux distribution you'd like, as [Ubuntu](http://www.ubuntu.com/) (or ditch Windows altogether and install linux as your main operating system once for all).  

## Account setup

Your username will be created according to the following schema (this is important to note for the next step, where you request a username)  

- first letter of first name + first 7 letters of last name.  
- Character accents will be removed (e.g. ò,ó,ö=>o)  
- Examples: Javier Domínguez => jdomingu, Maria Gómez => mgomez  

To get you account you can either
 
- open a [new issue](https://github.com/MARBIOS/biocluster-info/issues/new) with 'New user' as a subject and provide your name, e-mail and supervisor.  
- write an email to either Pablo or Ramiro.  

Either way, you will get an email with your username and password.  

Once you have your account, you can log in to the cluster via ssh like this:  

```
ssh username@biocluster
```

If you want to change your password, you can do it with the command

```
passwd
```

Your email forwarding should be set up by the administrator when your account was created. Any email sent to your user on the server will be forwarded to an email account of your choice. To create or update your email forwarding, paste an email address of your choice in a file called `.forward` in your home directory. For example:

```bash
cd
echo "john.doe@icm.cisc.es" > .forward
```

To test the forwarding, you can do this:

```bash
echo "success" | mail -s "biocluster email forward" <your username>
```

Forwarding your e-mail is important, as you won't get messages from the biocluster SGE engine unless you have an `*@icm.csic.es` e-mail address for security reasons.  

##Usage

- The cluster is only accessible inside the CMIMA network (i.e. using a cable connection in the institute, no WIFI)  
- If you want external access you have to talk to the people at the IT department of the ICM to get a username and password to TRITON, a server that acts as a gate keeper to the Institute's network.  
- You cannot take up more than 250GB of space on the `/home` partition, 400GB on the `/share/data` partition or 600 GB on the `/share/data2` partition (if there is enough room there). If you require more than this, talk to your supervisor and the cluster administrators. Go [here](https://github.com/MARBIOS/biocluster-info/wiki#disk-quota) to see the up to date quotas.  
- We encourage you to use your `/home` directory only for small-ish original datasets and final results. Please, create a directory with your name (or any name you fancy, i.e. the name of the Project you and your collaborators are working on) at `/genwork` and do all the heavy stuff there. You can also store your data at `/gendata` and work at `/scratch`. So, please, try to keep your `/home` tidy and as minimal as possible. Bear in mind that the number of users is growing, so in the near future we may have less than 250 GB of storage at `/home`.  
- If you have big original datasets, ask Pablo or Ramiro for assistance. All datasets that are public or can be downloaded again should go to `/gendata` or `/genwork`. At the moment, those volumes doesn't have a storage quota, so you are free to use as much space as you need (although this may change according to the users' needs).  
- The project you belong to cannot take up more than 2TB on either the `/home` or `/share/data` partition. If you require more than this, talk to your supervisor and the cluster administrators.  
- You are allowed no more than 5 simultaneous connections to the head node (which is a lot) and no more than 30 processes per session.  
- **DO NOT run any analysis on the head node** (see next section on how to run jobs properly). Any user process on the head node, running longer than 20 min. or taking more than 5GB of main memory (RAM), will be automatically terminated. The head node is closely monitored so if you try to misuse it by running many "small" jobs, this will be noticed. The reason for this "harsh" policy is that the head node is also responsible for the storage of all the data which is shared by everyone and supplied to the compute nodes for any jobs. If the head node becomes slow or breaks down, everything stops! It is therefore in your best interest to follow the rules.  
- And finally, **DO NOT run any analysis on the head node**. Seriously. Use the [qrsh](http://jazz.cmima.csic.es/trac/wiki/BioCluster/NewUser#RunningJobs) command to get an interactive session.  

## Running Jobs

To run analysis on BioCluster, you need to use the [GridEngine](http://jazz.cmima.csic.es/trac/wiki/BioCluster/GridEngine) system. You can do that interactively or in batch (non-interactive). It is recommended to wrap your jobs in scripts which you submit to the cluster queue.  

Some example scripts can be found [here](http://jazz.cmima.csic.es/trac/wiki/BioCluster/GridEngine#Howtobuildascript).  

Chapters 1 and 2 from  this documentation are a good place to start learning how to use the GridEngine. Also University of Auckland's documentation, which covers basic as well as more advanced topics is recommended  access it here. It is also recommended to check the manual pages for the respective commands you might need. For example:

```
man qsub
man qstat
man qdel
man qrsh
```

## Contact other users

If you want to contact all the users at once, send a message to biocluster at cmima.csic.es. This is the mailing list for the bioinformatics platform users. When you are added as a new user you should be included in this list.  

Also, you can go the geeky way and send a group email to all users within biocluster like this:  

```bash
# log in to biocluster
ssh username@biocluster

echo "your message here" | mail -s "subject goes here" users 

# OR

cat filename.txt | mail -s "subject goes here" users
```

At the moment, you **cannot** reply to those emails (you can if you use the mailing list) - your reply will **not** be delivered. We are looking for a better solution.
 
Better still, use the [issues](https://github.com/MARBIOS/biocluster-info/issues) functionality on GitHub, as it will make possible to track down any issue (well, that's the name of the tool) and work on it collaboratively.  

