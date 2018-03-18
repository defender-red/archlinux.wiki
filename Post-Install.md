This is a list of things I did after I installed Archlinux. This is for an old version so some of these might not be relevant. It's best to use this as a guide to what I might install



### Essentials

`pacman -S wpa_supplicant`  		# Allows you to connect to wifi, use "wifi-menu" once its installed

`pacman -S vim`

`pacman -S lynx`                        # Text browser

`pacman -S dialog`                 		# so I can use my qq script for admin managment

`pacman -S cronie `                		# So cron jobs work, remember to enable after install "systemctl enable 
cronie"
`pacman -S cifs-utils`             		# So can mount samba shares "mount -t cifs //192.168.0.1/volume9 /mnt"

`pacman -S sudo `                  		# Once installed and configured, trash root accounts bpasword so no logins 
can occur via shadow file

`pacman -S tmux `                 		# In "tmux.conf" add "set-window-option -g mode-keys vi" otherwise hilighting is impossible, no PgUp key on Mac
					# Note: 'ctl-B [' enters screen move mode, move keys press space to start hilight, move, enter adds to buffer. ctrl-b ] will paste

`pacman -S ibam`                   		# Batter management, see battery status

`pacman -S ipset`                  		# allows you to setup blocks of addresses in iptables

`pacman -S pm-utils`			# Power Management Utils

`pacman -S bind-tools`			# Installs dig,host,nslookup

`pacman -S wget`

`pacman -S pv`				# Allows you to pipe data through it so you can see how much data is being transfered

`sudo pacman -S unzip`

`sudo pacman -S rfkill`			# Controls Radio devices, ie Wifi & Bluetooth

`sudo pacman -S lsof`			# open files

`sudo pacman hdparm`			# hdparm -t /dev/sda	<- Speed test

`sudo pacman efibootmgr`		# For MacPro to interigate 'bios' variables

`rsync htop zsh` 

### Audio Setup
`pacman -S pulseaudio`

`pacman -S pulseaudio-alsa`

`pacman -S ffmpeg`

`pacman -S alsa-utils`			# Very important, installs volume controls, alsamixer

`pacman -S pavucontrol`		# For GUI

`pacman -S mplayer`

### Notes:

`cat /proc/asound/pcm`			# Lists available sound cards
`aplay -l`

by default the headphones work, low volume, adjust with alsamixer

### Development and compiling
`pacman -S gcc`                    		# So you can compile sources

`pacman -S linux-headers`

`pacman -S base-devel`		# Installs lots of packages for building source

`pacman -S cmake`

`pacman -S git`

`pacman -S dkms`				# Needed for modprob and compiling wifi drivers


neovim - need to build from git source https://github.com/neovim/neovim


### Optional but possibly needed
`pacman -S net-tools `             		# Installs ipconfig, which has beeen depreciated as its old "ip addr" is used instead but some apps refer to ipconfig

pacman -S

### Gui World
`pacman -S xorg`                   		# Installs X windows used by XFCE4

`pacman -S xfce4`

`pacman -S firefox`

### Power Management

`pacman -S powertop`			# Does calibrations to determine whats using power

You need to calibrate it, store the values, then reload them on reboot

`sudo powertop --html`			# does a calibration and stores the values in a html file

## WIFI Setup
get the broadcom drivers

compile them via get

makepkg -s 

creates a pkg which you then need to install

sudo pacman -U <createdpackagename>

### Crontab

The following are good examples of things need in crontab
@reboot /usr/bin/netctl start wlp2s0-highway

@reboot /usr/bin/powertop --auto-tune

@reboot /usr/bin/iptables-restore </etc/iptables.firewall.rules

### Bluetooth

pacman -S bluez bluez-utils

modprobe -r btusb			# Unloads it from memory and disables, ie no power use

rfkill block bluetooth			# disables Blue tooth ‘rfkill unblock bluetooth’ to renable


### Environment Setup

`alias ll='ls -lah'`

`alias lll='ls -lash'`

`export VISUAL=nano`

### Firewall setup
`systemctl enable iptables.service`
`systemctl enable ipset.service`

Minimum setup for iptables

    #  Allow all loopback (lo0) traffic and drop all traffic to 127/8 that doesn't use lo0
    -A INPUT -i lo -j ACCEPT
    -A INPUT -d 127.0.0.0/8 -j REJECT
    #  Accept all established inbound connections
    -A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT
    #  Allow all outbound traffic - you can modify this to only allow certain traffic
    -A OUTPUT -j ACCEPT
    #  Allow HTTP and HTTPS connections from anywhere (the normal ports for websites and SSL) although blocking
    # port 80 is advisable.
    -A INPUT -p tcp --dport 80 -j ACCEPT
    -A INPUT -p tcp --dport 443 -j ACCEPT

     #  Allow SSH connections
     #
     #  The -dport number should be the same port number you set in sshd_config
     #
     -A INPUT -p tcp --dport 22 -s 192.168.0.0/16 -j ACCEPT
     -A INPUT -p tcp --dport 22 -s 127.0.0.0/8 -j ACCEPT
     -A INPUT -p tcp --dport 22 -j DROP
     #  Allow ping
     -A INPUT -p icmp -j ACCEPT
    #  Log iptables denied calls
    -A INPUT -m limit --limit 5/min -j LOG --log-prefix "iptables denied: " --log-level 7
    #  Drop all other inbound - default deny unless explicitly allowed policy
    -A INPUT -j DROP
    -A FORWARD -j DROP
    COMMIT

Stick this is /etc/iptables.firewall.rules and use the iptables-restore command on the file

# Startup commands
crontab for root needs to initalize iptable rules using followinf line

`@reboot  /usr/bin/iptables-restore </etc/iptables.firewall.rules`

/etc/profile needs some basic configs to make life easier

# Global shell startups

`alias ll="ls -lh"`

`alias lll="ls -lah"`

This is a prompt with a date, useful so when issuing commands you can see how long they took and when you issued them. I also like to chnage the color of the user name so its red for admin and green for general user.

Red Prompt for user name

`export PS1='\t \[\e[0;35m\]\u\[\e[0m\]@:\[\e[0;32m\]\w\[\e[0m\]\$ '`

Green Prompt for user name

`export PS1='\t \[\e[0;32m\]\u\[\e[0m\]@:\[\e[0;32m\]\w\[\e[0m\]\$ '`







