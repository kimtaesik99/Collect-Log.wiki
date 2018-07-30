##These script is just simple code for collect log for ESXi host.

##This script will work on linux machine.


#!/usr/bin/bash
#!/usr/bin/expect

#ESXi log collect to Linux 
PW=Passw0rd
CMD="tar cvf /tmp/esxilog.tar /scratch/log/*.*"

expect -c "
set timeout 3
spawn ssh root@192.168.0.0 $CMD
expect 'Password:'
sleep 3
        send \"$PW\\r\"
#send \Passw0rd\\r\

spawn scp root@192.168.0.0:/tmp/esxilog.tar /tmp/
expect 'Password:'
sleep 3
        send \"$PW\\r\"
#send \Passw0rd\\r\

expect eof
"