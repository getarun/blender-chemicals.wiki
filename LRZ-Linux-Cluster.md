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
3a. For [sequential](http://www.lrz.de/services/compute/linux-cluster/batch_serial/) example script [parameters](http://www.lrz.de/services/compute/linux-cluster/batch_serial/#script)  
3b. For [parallel](http://www.lrz.de/services/compute/linux-cluster/batch_parallel/) example script [parameters](http://www.lrz.de/services/compute/linux-cluster/batch_parallel/#step1)  

#### [Serial Job management](http://www.lrz.de/services/compute/linux-cluster/batch_serial/#step3)
'sview' lists all running jobs  
1a. [with GUI](http://www.lrz.de/services/compute/linux-cluster/batch_serial/#gui)  
2. To find your submitted job in sview by selecting a cluster (upper right corner) and then right-click on your job and show info.