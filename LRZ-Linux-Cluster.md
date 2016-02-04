To further improve render times, the [Linux-Cluster of the LRZ](http://www.lrz.de/services/compute/linux-cluster/) may be utilized - further infos following!

1. Go to one of our institutes master use (Max, Peter Feulner) and get the credential for your user account
2. Go to [change initial password](https://idportal.lrz.de/r/entry.pl?Sprache=de) login with your lrz account (xxyyzzz) (same as email etc)
3. Look for your newly created access account and change its initial password
4. Login your Cluster-Node with  'ssh -Y lxlogin1.lrz.de -l xxyyyzz'  The -Y is for blind trusted X11 connection ("remote window control"), and xxyyyzz denotes your new account
5. Get your abosulte path with 'pwd', this is  your destination path
6. Copy the local data you need with scp local/file xxyyzzz@lxlogin1.lrz.de:/destination/path to the cluster
[File system information](http://www.lrz.de/services/compute/linux-cluster/files/)
