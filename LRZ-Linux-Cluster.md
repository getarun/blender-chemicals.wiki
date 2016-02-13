To further improve render times, the [Linux-Cluster of the LRZ](http://www.lrz.de/services/compute/linux-cluster/) may be utilized - further infos following!
#### Account creation  
1. Talk to one of our institutes master use (Max, Peter Feulner) and get the credential for your user account
2. Go to [change initial password](https://idportal.lrz.de/r/entry.pl?Sprache=de) login with your lrz account (xxyyzzz) (same as email etc)
3. Look for your newly created access account and change its initial password
4. Login your Cluster-Node with  'ssh -Y lxlogin1.lrz.de -l xxyyyzz'  The -Y is for blind trusted X11 connection ("remote window control"), and xxyyyzz denotes your new account
5. Get your abosulte path with 'pwd', this is  your destination path
6. Copy the local data you need with scp local/file xxyyzzz@lxlogin1.lrz.de:/destination/path to the cluster
[File system information](http://www.lrz.de/services/compute/linux-cluster/files/)

#### Job creation
1. Do not perform any calculation on the login-nodes! Use batch scripts (SLURM) instead
2. Find out which node you want to use. See a list for [specifications](http://www.lrz.de/services/compute/linux-cluster/job_processing/) to decide which node suites you best.
3. Typical SLURM jobs look like like [these](http://www.lrz.de/services/compute/linux-cluster/batch_parallel/example_jobs/)  
3a. For [serial](http://www.lrz.de/services/compute/linux-cluster/batch_serial/) example script [parameters](http://www.lrz.de/services/compute/linux-cluster/batch_serial/#script)  
3b. For [parallel](http://www.lrz.de/services/compute/linux-cluster/batch_parallel/) example script [parameters](http://www.lrz.de/services/compute/linux-cluster/batch_parallel/#step1)  

#### [Serial Job management](http://www.lrz.de/services/compute/linux-cluster/batch_serial/#step3)
'sview' lists all running jobs  
1a. [with GUI](http://www.lrz.de/services/compute/linux-cluster/batch_serial/#gui)  
2. To find your submitted job in sview by selecting a cluster (upper right corner) and then right-click on your job and show info.


#### Examples
See [this limits and options](http://www.lrz.de/services/compute/linux-cluster/batch_serial/limits/#limits) and [SBatch switches](http://www.lrz.de/services/compute/linux-cluster/batch_parallel/specifications/)  
Working on mpp2 (50h queque atm), your slurm.cmd may look like this:

`#!/bin/bash`  
`#SBATCH -o /home/hpc/t2235/ga32xan2/log-slurm.out`  
`#SBATCH -D /home/hpc/t2235/ga32xan2/render`  

`#SBATCH -J render-build-test`  
`#SBATCH --get-user-env`  
`#SBATCH --clusters=mpp2`  
`#SBATCH --cpus-per-task=20`  
`#SBATCH --mem=20000mb`  
`#SBATCH --mail-type=end`  
`#SBATCH --mail-user=ga32xan@mytum.de`  
`#SBATCH --export=NONE`  
`#SBATCH --time=01:00:00`  

`source /etc/profile.d/modules.sh`  

`set -xv`  
`pwd`  
`export OMP_NUM_THREADS=20`  
`#you are now in the working directory speified in -D /../../../path, so calling blender in a parent folder is ../blender`  
`../blender -b ../promotion-new-linking-w-copo-scene.blend -o //render/ -x 1 -F PNG -s 1 -e 10 -t 20 -a`  

`# OPTIONS for this command: `  
`# -E [BLENDER_RENDER,CYCLES,BLENDER_GAME]`  
`# -x for enabling file extensions in output`  
`# -s for setting the start frame`  
`# -e -------"-------   end frame`  
`# -a to start render the animation ... omit if rendering single image`  
`# -t number of threads to use (auto if no -t option is given)`  
`# -F for file utput format (exr not on all systems)`  
`#- o // is output in same directory as blender file //render/ is in a folder render next to the blender file`  
