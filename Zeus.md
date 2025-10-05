# Zeus Server

# Directions to request an account for new users:

1. HPC Account request form https://reg-hpc.technion.ac.il/

2. Detailed information on the cluster  https://cis.technion.ac.il/en/hpc-cluster/

3. Under "Software packages", specify the software you will work with, for example: Gaussian, Molpro, Q-Chem, Orca etc.

5. New users should specify Budget owner Alon Grinberg Dana, alon@technion.ac.il, phone: 073-378-2117.


# Setup
After your account has been opened, create a shortcut on your computer to ZEUS:

Go to Files -> Other Locations -> fill in the search bar the following: "sftp://[user@zeus.technion.ac.il](mailto:user@zeus.technion.ac.il)/" (do not forget to replace "user" with your user name). Type your password and enter to your home directory on ZEUS. Right-click on this path on the left side -> Add Bookmark -> rename to "ZEUS".

For installation of software such as RMG-Py and ARC, refer to:

- [RMG-Py (3.7)](https://github.com/DanaResearchGroup/wiki/wiki/Zeus%3A-RMG-%283.7%29-Installation)
- [RMG-Py (3.9)](https://github.com/DanaResearchGroup/wiki/wiki/Zeus%3A-RMG-%283.9%29-Installation)

# Gaussian
* In order to execute Gaussian, the following command should be added to the submit script:

  `source /usr/local/g09/setup.sh`

* Each compute node contains 80 cores and 378 GB RAM, and the available queues:
zeus_all_q (24 h), zeus_long_q (72 h), zeus_short_q (3 h).

* One can work on GPUs (2 GPU nodes are available for public usage), the queue is  gpu_v100_q.
Each GPU node contains 40 cores, 4 Tesla V100 graphical cards, and 378 GB RAM.

# Queues

You can submit PBS jobs on Zeus to following public queues defined on 24 compute nodes:  

- zeus_short_q (3 h)
- zeus_all_q   (24 h)
- zeus_combined_q   (24 h)
- zeus_new_q   (72 h)
- zeus_long_q  (168 h)
- mafat_new_q  (3600 h)
- alon_q  (3600 h)

We have three nodes, each with 384 CPUs and 1.5 GB RAM, all three belong to alon_q
More nodes with similar specs are available on mafat_q
We pay per CPU hour for all queues other than alon_q and mafat_q which are free for our group. But this does not mean we shouldn't use the other queues to avoid putting too much pressure on our queue.

Group members should use up to 200 CPUs simultaneously on alon_q, if you need more resources try using other queues to be considerate and share the server. If you have a large campaign and you need more resources from alon_q, notify about it in advance on Slack under #servers channel with an estimation of how many CPUs you'll be using and the expected duration.

Each compute node contains 80 core-threads and 378 GB RAM.
zeus_new_q is defined on six nodes with 128 core-threads and 1 TB memory each.
alon_q is defined with 1.5 TB memory on each node.

GPU nodes:  gpu_v100_q
Each GPU node contains 40 CPU cores, 4 Tesla V100 graphical cards and 378 GB RAM

# Misc

To check your disk quota on PBS do: `quota -vs`

# More info

find detailed information  regarding ZEUS cluster at the following web-page:  https://cis.technion.ac.il/en/hpc-cluster/

For support on all issues related to ZEUS - questions, software installation, quota increase and other requests, etc., see https://cis.technion.ac.il/en/hpc-support/
