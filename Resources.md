ITaP [Research Computing](https://www.rcac.purdue.edu) is providing exclusive access to
high-performance compute nodes for each person. This includes not just a powerful system
with many cores and abundant memory, but also a high-performance file system to work with
the [dataset](Dataset). You can get the full details on all the information available
regarding Purdue's community cluster program on the website.

<br>

Account
-------

Each participant should have been given a temporary username (something like "trainXX")
and its associated password.

<br>

Computing
---------

You can get on the cluster in a few different ways. The original, classic
thing to do is to login via a secure shell on the command-line (i.e., `ssh
trainXX@halstead.rcac.purdue.edu`).

For this competition it is expected that most folks will want to use the
dedicated [Gateway](https://workshop.halstead.rcac.purdue.edu) interface
deployed just for this purpose. You can browse and edit files, get a shell,
launch a full remote desktop, and launch applications like Jupyter and RStudio
on compute nodes.

If you are working directly with the scheduler via the terminal (over SSH or
in the remote desktop), you'll need to specify the allocation, as such:

```
trainXX@halstead-fe01:~ $ sinteractive -A workshop -t 06:00:00 -N1 -n20 --reservation=aitp
...

trainXX@halstead-a123:~ $ ...
```

**NOTE: Do not request more than one node.**

<br>

Data Storage
------------

High-performance computing clusters employ multiple data storage systems, each
designed for a specific purpose. Each of these file systems are networked and
available on each and every node in the cluster in exactly the same way (i.e.,
at the same path). With your account, you will have both a _home_ directory and
a _scratch_ directory.

Your _home_ directory (e.g., `/home/trainXX/`) is extremely limited in capacity (25
GB) and will not be sufficient for this competition. Your _scratch_ directory is on a
different file system but available in the same way (e.g., `/scratch/halstead/t/trainXX/`).
There is a per user 100 TB (1M file) quota, so plenty of space.

Your first order of business should be to clone the fork you made of this repository
there and then copy over the dataset from this public space.

```
trainXX@halstead-a123:~ $ mkdir $CLUSTER_SCRATCH/data
trainXX@halstead-a123:~ $ rsync -avhP ~glentner/public/datasets/noaa/gsod/archive/ $CLUSTER_SCRATCH/data/
```

<br>

Software
--------

More details will be provided on the [Technology](Technology) wiki page. Most of the
software tools, frameworks, and compilers you could want are already provided on the
cluster, and available via the _module_ system.

<br>

---

Previous: **[Scoring](Scoring)** &nbsp; | &nbsp;
Next: **[Technology](Technology)**
