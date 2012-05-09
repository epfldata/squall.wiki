Note: This page is of no relevance to people outside EPFL.

### Basic cluster information
* 4 blades named icdatasrv[1-4], each consisting of 22 dual-core local zones: 176 workers in total
* Each node has 2GB of main mamory
* Storm master, Storm UI and Zookeeper are all running on icdatasrv2

### Where are databases located on the cluster?
A 0.1-scalling factor TPC-H database from icdatasrv1 at the following location:
`/export/home/avitorovic/queries/tpch/0.1G`. Inside
`/export/home/avitorovic/queries/tpch/`, you can find
TPC-H databases of different sizes as well (1G, 2G, 4G, 6G, 8G and 10G).

### Can I access the cluster outside EPFL?
Yes, by using VPN. More information can be found at <http://network.epfl.ch/en/Intranet%20access%20outside%20EPFL/Home/>.

### How to avoid entering password 88 times each time I run `graspOutput.sh`?
In order not to enter your password each time you run `graspOutput.sh`, you have to create and use a pair of private/public \verb|ssh| keys. Run all the following sets of commands from *your local machine*. First, we need to backup existing keys:

    cd ~/.ssh
    mkdir backup
    cp id_rsa* backup

Now, we generate a new rsa pair, with all the default parameters (if you are asked something, just hit Enter):

    ssh-keygen -t rsa

Now use ssh to create a directory `~/.ssh` as user teamX (instead of 'X', put your team number) on all the icdatasrv[1-4] machines. (The directory may already exist, which is fine). Note that each global zone icdatasrvY shares home directory with all of its local zones icdatasrvY[1-22]. Thus, you have only to share keys with global zones icdatasrv[1-4].

    local@local:~> ssh teamX@icdatasrv1 mkdir -p .ssh
    teamX@icdatasrv1's password: 
    local@local:~> ssh teamX@icdatasrv2 mkdir -p .ssh
    teamX@icdatasrv2's password: 
    local@local:~> ssh teamX@icdatasrv3 mkdir -p .ssh
    teamX@icdatasrv3's password: 
    local@local:~> ssh teamX@icdatasrv4 mkdir -p .ssh
    teamX@icdatasrv4's password: 

Finally append local's new public key to `teamX@icdatasrv[1-4]:.ssh/authorized_keys` and enter your password one last time per blade:

    local@local:~> cat .ssh/id_rsa.pub | ssh teamX@icdatasrv1 'cat >> .ssh/authorized_keys'
    teamX@icdatasrv1's password: 
    local@local:~> cat .ssh/id_rsa.pub | ssh teamX@icdatasrv2 'cat >> .ssh/authorized_keys'
    teamX@icdatasrv2's password: 
    local@local:~> cat .ssh/id_rsa.pub | ssh teamX@icdatasrv3 'cat >> .ssh/authorized_keys'
    teamX@icdatasrv3's password: 
    local@local:~> cat .ssh/id_rsa.pub | ssh teamX@icdatasrv4 'cat >> .ssh/authorized_keys'
    teamX@icdatasrv4's password: 

Keep in mind that you still have to add each zone (88 of them) to a set of known hosts, wrt your local machine. However, you have to do this only once.