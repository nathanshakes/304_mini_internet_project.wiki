# Changes to Mini-Internet Platform
### start_304
start_304 is a bash script used to start the 304 mini-internet. It preforms several actions before and after starting the mini-internet. The script checks that the necessary prerequisites are installed if not it will ask the user if they would like them installed. The script will then estimate the memory and CPU requirements based on the amount of ASes in the config files using the stats from the previous years runs and ensure that the system has enough specs to be able to handle the mini-internet. It’ll then make. The script will then start the mini-internet. Once the mini-internet has started it will run the save_304 script in a detached terminal. It will also remove all link speed controls so that there is no restrictions for lab 5. 

### SSH Port Numbers
The ssh port numbers for the SSH containers and the measurement containers were changed from 2000+AS and 2099 respectively to 52000+AS and 52099. These changes were made in the platform/setup/container_setup.sh for the shh containers and platform/setup/connect_services.sh for the measurement container.
I also changed the console output message at the bottom of the platform/setup/save_configs.sh file to reflect the changes to port number. This is just a message that is outputted to the console when ./save_configs is run in the ssh containers. It doesn’t change the platforms functionality.

### Save_304
I have added a script called save_304.sh into the platform/utils/save_and_restore/ directory. This script will run ./save_configs in each ssh container and move the saved configs to the students_config directory. It will do this every hour and will be automatically run by the start_304 script. This script has a variable inside it that lists all of the containers to be backed up. This needs to be changed if not running the standard 84 AS configuration.

### Mount Scripts
Following the previous implementation of the mini internet I mounted a scripts directory to the hosts. The scripts are pulled from the platform/config/course_scripts directory. Adding scripts to that folder will add them to the hosts in the scripts/directory. Currently this is used for one of the labs to simulate an attack on a host as part of a firewall lab as well as some of the cyber security demonstrations.

### Subnet change
To align with the previous version of the 304 mini-internet I changed the router to router links from a /24 subnet to a /30 subnet.

### Extra links in L2 network
The code has been modified to also take a l2_hosts.txt.extra which can include extra links between hosts on the level 2 network. This is used to add links between the different networks (West-net, Mid-net & East-net) in the labs.

### Enable forwarding on hosts
The L2 network used in the labs uses Linux hosts as routers to achieve this packet forwarding had to be enabled on the hosts.

### Change Switches to Linux Containers
Normally mini-internet uses OVS Switches in the level 2 lab network to pass packets between the hosts. Because we aren’t needing any level 2 features I replaced these with Linux hosts and used a bridge to forward packets between the interfaces. This significantly reduced server load.

### Custom host docker images
Custom docker images have been used on the hosts in the platform which has added iptables, iproute2 and netcat used in labs. 

###Attack AS
A custom AS has been added to the mini-internet for demonstrating networking attacks. This AS using a custom attack host with extra tools used to preform networking attacks such as python, scapy, hping3, ZMap, Masscan. This AS is the last full AS in the provided documentation.

