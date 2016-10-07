# Install Instructions

## The virtual machine

you need
* Virtualbox
* Vagrant
* Ansible
Sorry. Ansible does not works on Windows. There are some workarounds you can try (https://www.azavea.com/blog/2014/10/30/running-vagrant-with-ansible-provisioning-on-windows/)

```
git clone https://github.com/tcomerma/divaStats.git
cd divaStats
vagrant up
```

Warning: Once the vm is up, shut it down and start it again. There's something still to fix 
```
vagrant halt
vagrant up
```


## Collecting logs
You need to 
* Copy the files from `manager_server` to `c:\Scripts\elk\`. Cygwin is required, but diva always install it.
* Create an scheduled task to run the script at 1:00 am
* Modify script to add diva database credentials and the address of the vm.

If you don't like to make the process automatic:
* You can execute the `genera_logs_elk.bat` adding a day as parameter to get the logs of that day.
* Manually copy logs to `/var/data/logstash/diva` and logstash will load them
