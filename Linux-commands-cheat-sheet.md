### Copy file from one machine to another
```
scp username@from_host:file.txt /local/directory/ (Copy file from a remote host to local host)
scp file.txt username@to_host:/remote/directory/ (Copy file from local host to a remote host)
scp -r username@from_host:/remote/directory/  /local/directory/ (Copy directory from a remote host to local host)
scp -r /local/directory/ username@to_host:/remote/directory/ (Copy directory from local host to a remote host)
scp username@from_host:/remote/directory/file.txt username@to_host:/remote/directory/ (Copy file from remote host to remote host)
```

### Create and unpack tar archive
```
tar -czvf filename.tar.gz /path/to/dir (create arhive of the folder)
tar czvf filename.tar.gz /path/to/dir file2 file3 (create arhive with multiple files)
tar -czvf filename.tar.gz --exclude='subdir1/*' --exclude='subdir2/*' /path/to/dir (create archive with excludes)

tar xvzf filename.tar.gz (Unpack archive. x - extract, v - verbose or list all files, z - uncompress gzip, f - file name)
```

### Unpack zip archive
```
unzip filename.zip -d /path/to/dir (unpack archive to particular folder) 
unzip filename.zip (unpack archive to current folder)
```

### Check file/directory size 
```
du -sh /path/to/dir (show particular dir size)
du -sh /path/to/dir/* (show all files and directories sizes in particular dir)
```

###  Start stop service
`sudo service service-name [start/stop/restart/reload]`

### Search file in file system
`sudo find /home/user1/test -name photon.couch`

### Search directories in file system older than 10 days and remove them
`find /home/user1/test -type d -maxdepth 1 -ctime +10 -exec rm -rf {} \;`

### Search content in file system
sudo grep -r "phrase to search" /home/user1/test

### Set folder/file permissions recursively
```
sudo chmod -R 555 /home/user1/test\
4 - read\
2 - write\
1 - execute
```

### Set folder/file group and owner
`sudo chown -R user_name:group_name /home/user1/test`

### Edit and apply network config (ubuntu)
```
vim /etc/netplan/50-cloud-init.yaml
netplan apply
```

### Check if port is used or not
```
sudo lsof -i -P -n | grep LISTEN
sudo netstat -tulpn | grep LISTEN
sudo lsof -i:22 ## see a specific port such as 22 ##
sudo nmap -sTU -O IP-address-Here
https://www.cyberciti.biz/faq/unix-linux-check-if-port-is-in-use-command/
```

### Tail/Head
```
sudo tail -n 20 /var/log/nginx/error.log (show last 10 lines)kubect
sudo tail -f -n 20 /var/log/nginx/error.log (monitor last 10 lines)
sudo head -n 20 /var/log/nginx/error.log(show first 20 lines)
sudo head -n 20 /var/log/nginx/error.log | tail -n 5 (from 15th to 20th)
```

### OS and hardware
```
cat /etc/os-release (check OS version)
free (view available RAM memory)
free -m/g (view available RAM memory in Mb/Gb)
lscpu (cpu info)
cat /proc/cpuinfo (cpu info by each cpu)
top or htop (process monitor)
nproc --all (cpu count)
```

### User administration
`
usermod -d /newhome/username username (Change the user's home directory)
`\
`
usermod -d -m /newhome/username username (Change the user's home directory + Move the contents of the user's current directory)
`\
`
usermod -aG docker username (Adde user to a particular secondary group)
`



### Other useful commands
```
whereis apt-get (find program location, e.g. apt-get)
sudo cat /var/log/nginx/error.log (show file content)
sudo apt-get install -y package_name (silent package installation)
sudo cat etc/passwd (view users information: username, group, home directory etc.)
```
