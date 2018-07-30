#These script are just simple code for collect linux log to windows machine.

#This code will work on linux machine, and this code send linux log to windows machine.

Today=`date +%Y%m%d`
Host=`hostname`
mount -t cifs //192.168.0.1/Log /kts -o username=administrator,password=Passw0rd
sleep 5

#collect all of logs in /var/log/
tar cvf /tmp/linuxlog.tar /var/log/*.* 
cp /tmp/linuxlog.tar /kts/$Today"_"$Host"_linuxlog.tar"

#collect log only messages
cp /var/log/messages /kts/$Today"_"$Host"_messages.log"

sleep 5
umount /kts