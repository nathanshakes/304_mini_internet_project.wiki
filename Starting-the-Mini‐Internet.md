Starting the mini-internet should be as easy as running the start_compx304.sh script if all the previous steps have been completed. Please note that this script can take several hours to run, because of this I recommend using the screen package to create a new terminal window that will keep running even when you disconnect from ssh, this way if your ssh connection times out or closes it won't kill the script. To start a new Screen run:
```
screen -S miniStart
```
This will bring you to a new terminal window which you can run the start_compx304.sh script. To disconnect from the terminal window press:
```
ctrl a + d
```
Then to reattach to the window use the command:
```
screen -R miniStart
```

Once this script has completed the mini-internet is started.


Note: this script can run into random errors so it's best to check on it periodically and rerun it if needed.  