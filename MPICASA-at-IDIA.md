# MPICASA at IDIA: Notes on Implementation

# Introduction

CASA is one of the most commonly used pieces of radio astronomy, and features in most, if not all, of the calibration and imaging pipelines that are used to process  radio interferometric data

Additionally, many CASA tasks have been written using OpenMP to provide parallel processing which, when combined with MPICASA, provides a powerful way to increase the efficiency of a CASA workflow. 

This article describes how to integrate MPICASA and CASA within the IDIA environment. 


# MPICASA Usage

MPICASA is a wrapper for MPIRUN. MPICASA, MPIRUN and the associated binaries that comprise the HPC service are all bundled up in CASA binary release. 

As with MPIRUN, MPICASA executes a (CASA) binary, and manages the accounting and processing of the many threads that would be running on a single node and a cluster. 

The native usage of MPICASA for a single node looks as follows: 
`mpicasa -n 16 /path/to/casa --arg1` `--``arg2 -c blah.py`   

**This command (sans the** `**-n 16**` **part) can be included in an** `**SBATCH**` **script to be executed on a SLURM cluster.** Alternatively, if password-less `ssh` access is available to a pool of nodes, (e.g., using `ssh-agent`), you can use a *host-file* to define a cluster:


    #Contents of my-cluster.txt
    localhost slots=2
    machine1.domain.ac.za slots=12
    machine2.domain.ac.za slots=200
    192.168.10.1 slots=3

This is an example of how to define a heterogeneous cluster, which can then be used as follows:

`mpicasa --hostfile my-cluster.txt /path/to/casa --arg1 --arg2 -c blah.py`

Typically used `mpirun` parameters can also be passed to `mpicasa`:

`mpicasa --hostfile my-cluster.txt --map-by node /path/to/casa --arg1 --arg2 -c blah.py`

The `--map-by node` parameter is useful when trying to run a *flagging* job.


# The Problem

The MPICASA usage illustrated above is not directly implementable on an IDIA system, expressly because of the use of Singularity containers. 

The prescribed mode of using MPI with Singularity is to have the `mpirun` command (and associated services, e.g., `orted`) available *outside* the container. Moreover, the CASA binary is not directly available but is accessed through a container using a `singularity exec` call.  You can read more about this at the following webpage:
http://singularity.lbl.gov/docs-hpc

Therefore, we need to have a service to provide the `mpicasa` that executes a Singularity command, rather than a CASA command. 

# Modules
## Installing

Modules are widely used in the HPC world.  Consult the following documentation to read more and to install Modules:
https://github.com/cea-hpc/modules/
[http://modules.sourceforge.net/](http://modules.sourceforge.net/)

In Ubuntu, install the dependencies:
`$ sudo apt install -y dejagnu autoconf automake autopoint tcl-dev`

Then, clone the Modules repo:
`$ git clone https://github.com/cea-hpc/modules.git`

CD into the Modules directory, and install it:

    $ ./configure
    $ make
    $ make install

To run the test module, run the following:
`$ make testinstall`

Finally, clean stuff up:
`$ make clean`

If you haven’t defined a different installation PREFIX, then your package will be located in the following place:
`/usr/local/Modules`

Finally, you need to make the module tools available:
`$ ln -s /usr/local/Modules/init/profile.sh /etc/profile.d/modules.sh`
`$ ln -s /usr/local/Modules/init/profile.csh /etc/profile.d/modules.csh`


## Setting up an MPICASA Module

You need to get a recent, stable version of CASA. Here’s an example of how to fetch and untar the CASA binaries:
`$ curl https://casa.nrao.edu/download/distro/linux/release/el7/casa-release-5.3.0-143.el7.tar.gz | tar xzv`

Your CASA binaries are now in a directory `/path/to/casa/casa-release-5.3.0-143.el7/`, for example. 

Module files are located in: `/usr/local/Modules/modulefiles/`. Create a module file for MPICASA called `mpicasa`:


    #%Module1.0#####################################################################
    ##
    ## module-git modulefile
    ##
    proc ModulesHelp { } {
        puts stderr "\tThis module provides the mpicasa and associated services for parallelized CASA."
    }
    
    module-whatis "Provides mpicasa and associated service binaries for CASA."
    
    conflict mpicasa
    prepend-path PATH ~/mpicasa/casa-release-5.3.0-143.el7/bin
    setenv mpicasa mpicasa
    

Here’s an example of how to use it:

    frank@hotdog:~$ module load module-mpicasa
    frank@hotdog:~$ which mpicasa
    /home/frank/mpicasa/casa-release-5.3.0-143.el7/bin/mpicasa
    frank@hotdog:~$ mpicasa --version
    casa (OpenRTE) 1.10.4
    
    Report bugs to http://www.open-mpi.org/community/help/
    frank@hotdog:~$ mpicasa -h
    casa (OpenRTE) 1.10.4
    
    Usage: casa [OPTION]...  [PROGRAM]...
    Start the given program using Open RTE
    
       -allow-run-as-root|--allow-run-as-root
                             Allow execution as root (STRONGLY DISCOURAGED)
       -am <arg0>            Aggregate MCA parameter set file list
       --app <arg0>          Provide an appfile; ignore all other command line
                             options
       --bind-to <arg0>      Policy for binding processes. Allowed values: none,


# CASA Container for MPICASA

We’ve now taken care of providing the `mpicasa` binaries on the system. Now we need to provide an appropriate CASA installation that’s robust for usage on a single node and a cluster. 


## Problem

CASA tasks are accessed through an IPython binding. IPython typically logs output to an `sqlite` database — which is *not* threadsafe across a series of nodes. Users will encounter many errors when trying to use CASA with `sqlite` logging enabled (as it is, by default): 


    stderr.tclean.11369:[TerminalIPythonApp] ERROR | Failed to open SQLite history /users/frank/.casa/ipython/history.sqlite (disk I/O error).
    stderr.tclean.11369:[TerminalIPythonApp] ERROR | Failed to open SQLite history /users/frank/.casa/ipython/history.sqlite (disk I/O error).
    stderr.tclean.11369:[TerminalIPythonApp] ERROR | History file was moved to /users/frank/.casa/ipython/history-corrupt.sqlite and a new file created.
    stderr.tclean.11369:[TerminalIPythonApp] ERROR | Failed to create history session in /users/frank/.casa/ipython/history.sqlite. History will not be saved.

Here’s another example of related sqlite errors:

    stderr.tclean.11371:  File "/opt/casa-prerelease-5.3.0-126.el7/lib/python2.7/site-packages/IPython/core/history.py", line 60, in needs_sqlite
    stderr.tclean.11371:[TerminalIPythonApp] ERROR | Failed to create history session in /users/frank/.casa/ipython/history.sqlite. History will not be saved.

**Removing** the `history.sqlite` file *does not work*, since IPython, by default, tries to open a new file when CASA is called. 

Therefore, its important to use the `HistoryManager` to switch history logging *off.* Users need not be worried about this, since the CASA log files are the canonical record of history logs anyway.

## The MPICASA Container

The `HistoryManager` needs to be switched off in a CASA container. This can easily be achieved when bootstrapping the container:

    BootStrap: yum
    OSVersion: 7
    MirrorURL: http://mirror.centos.org/centos-%{OSVERSION}/%{OSVERSION}/os/$basearch/
    Include: yum
    
    # If you want the updates (available at the bootstrap date) to be installed
    # inside the container during the bootstrap instead of the General Availability
    # point release (7.x) then uncomment the following line
    UpdateURL: http://mirror.centos.org/centos-%{OSVERSION}/%{OSVERSION}/updates/$basearch/
    
    %setup
            echo "Copying CASA Binaries to ROOTFS"
            cp casa-prerelease-5.3.0-126.el7.tar.gz $SINGULARITY_ROOTFS
    
    %environment
            export LC_ALL=C
            export PATH=/opt/casa-prerelease-5.3.0-126.el7/bin/:$PATH
            export PATH=/opt/sing-release-2.5/bin/:$PATH
    
    %post
            yum -y install centos-release-scl
            yum -y install wget vim svn git gcc cmake python libXrandr-dev* libXcursor-dev* libXinerama-dev* libfontconfig-dev* libfontconfig fontconfig-dev libXft* libGL* libGL-dev* fontconfig-dev* libSM-dev* libX11-dev* libXext-dev* libXi-dev* libXrender-dev* sqlite
            mkdir -p /opt
            wget -O - https://alma-dl.mtk.nao.ac.jp/ftp/casa/distro/linux/release/el7/casa-release-5.1.2-4.el7.tar.gz | tar xz
            tar xzvf casa-prerelease-5.3.0-126.el7.tar.gz
            mv casa-prerelease-5.3.0-126.el7 /opt/
            # Update the Config file to log to memory only.
            sed -i 's/__configs.HistoryManager.hist_file.*/__configs.HistoryManager.hist_file=":memory:"/g' /opt/casa-prerelease-5.3.0-126.el7/lib/python2.7/start_casa.py
            sed -i "68i\ \ \ \ __configs.HistoryManager.enabled=False" /opt/casa-prerelease-5.3.0-126.el7/lib/python2.7/start_casa.py
    
    %runscript
            casa "$@"
            exit

This script downloads a recent version of the CASA binaries (5.1.2, for example), and edits the `start_casa.py` script to switch the history manager *off*. This produces a container that can be used for HPC operations. 


# MPICASA at IDIA

Now CASA can be used in HPC modes. In this section, I illustrate how to use MPICASA in several environments. Assume that your HPC enabled CASA container (i.e., with `HistoryManager` switched off) is located in the path `/data/exp_soft/containers/casa-hpc.simg`.

## Single Node

Firstly, you need to use the Module (assuming that Modules have been setup):
`$ module load mpicasa`

Since CASA tasks are parallelised using OpenMP, you can use the parameter `OMP_NUM_THREADS` to provide fine grained control to parallel tasks. Set this as follows, in bash:
`$ export OMP_NUM_THREADS=4`

You can then enter an interactive CASA shell as follows:
`$ mpicasa -n 16 /usr/bin/singularity exec /data/exp_soft/containers/casa-hpc.simg "casa"` `--``nologger` `--``log2term` `--``nogui`

This will start an interactive CASA session that will access 16 CPUs for parallel tasks. 

You can also run a single script as follows: 
`$ mpicasa -n 16 /usr/bin/singularity exec /data/exp_soft/containers/casa-hpc.simg "casa"``--``nologger` `--``log2term` `--``nogui -c my-cal-script.py`


## Small Cluster

Firstly, you need to use the Module (assuming that Modules have been setup):
`$ module load mpicasa`

You can also run MPICASA using a small cluster by providing a file with a list of hostnames, as described above. In this case, you can also start an *interactive* session as follows:
`mpicasa` `--``hostfile my-cluster.txt` `--``map-by node /usr/bin/singularity exec /data/exp_soft/casa-hpc.simg` `"``casa``"` ```--``nologger` `--``log2term`

Correspondingly, you can simply execute a single script as follows:
`$ mpicasa --hostfile my-cluster.txt --map-by node /usr/bin/singularity exec /data/exp_soft/containers/casa-hpc.simg "casa"--nologger --log2term --nogui -c my-cal-script.py`

Note that the `--``map-by node` parameter is optional. This tag distributes job in a round-robin fashion across your nodes, thereby ensuring that the full RAM capacity is available for your job.

Changing the `OMP_NUM_THREADS`  parameter will have to be done on each of the nodes. This is achieved by using the `mpicasa`'s `-x`parameter:
`$ mpicasa --hostfile my-cluster.txt --map-by node -x OMP_NUM_THREADS=4 /usr/bin/singularity exec /data/exp_soft/containers/casa-hpc.simg "casa"--nologger --log2term --nogui -c my-cal-script.py`


## SLURM Cluster

You can using `srun` or `sbatch` to run a CASA job. Your script needs to load the relevant module when running a job. Here’s an example of an SBATCH script that changes the `OMP_NUM_THREADS` parameter and executes a MPICASA/CASA job:


    #!/bin/bash
    #SBATCH -N 3-3
    #SBATCH --tasks-per-node 32
    #SBATCH -J flagdata
    #SBATCH -m plane=8
    #SBATCH -o casameer-batch-1531320566-flagdata.sh.stdout.txt
    #SBATCH -e casameer-batch-1531320566-flagdata.sh.stderr.txt
    #Run the application:
    module load mpicasa
    export OMP_NUM_THREADS=4
    mpicasa /usr/bin/singularity exec /data/exp_soft/containers/casa-hpc.simg  "casa" --nologger --log2term --nogui -c flagdata.py

