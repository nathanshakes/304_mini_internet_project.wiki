In the case of an accidental restart, you can restore the student's configurations from the hourly backups. To do this first start the mini-internet as normal, then navigate to the students_config directory and find the latest viable backup from before the restart. 
Note: there will be a folder created as soon as the mini-internet starts up which would contain black configs so pick one before the restart time not just the latest folder. Also, check that the latest viable backup contains all the student's AS's as the mini-internet may have restarted during backups meaning the latest folder is incomplete, I'd go with one backup before the restart to be safe. 
Once you have found the latest viable backup go into the directory and run the following command to copy the student configurations to the restore directory:
```
sudo cp * ../../restore/
```
Then go to the platform directory and run:
```
sudo ./utils/save_and_restore/restart_mini_internet.sh -r -g {StudentASNumbers}
```
where StudentASNumbers is comma-separated values with no spaces (eg. 3,4,5,6}.

Please note that this is not a complete restore and will not restore all of the lab hosts fully (Only IPs and default routes) and it will not restore SSH passwords and SSH keys meaning all the SSH keys will have to be redistrubuted.