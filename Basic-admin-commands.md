### User Admin
`sudo lspci -k`                               	<- List all PCI devices

`in vi "set nowrap"`

`du -sh .eclipse/ `                           	<- directory space

`useradd fred `                               	<- add user

`passwd fred  `                               	<-change his password

`usermod -a -G http fred `                    	<- Add user to group

`id fred`                                     	<- Show users assigned groups

### Mount windows share needs (cifs-utils package)
`mount -t cifs //192.168.0.1/volume1 /root/mnt`


### Find unassigned users (run as root)
`cut -f 1 -d : /etc/passwd | while read i; do find / -user "$i" 2>/dev/null | grep -q . || echo "$i"; done`

### For Groups
`cut -f 1 -d : /etc/group | while read i; do find / -group "$i" 2>/dev/null | grep -q . || echo "$i"; done`

/etc/skel/ <-Skeleton for new users any file gets copied from there to their home directory

`find {,/usr}/{,s}bin -printf '%f\0' | xargs -0 whatis | sort | less` 	<- List commands available

