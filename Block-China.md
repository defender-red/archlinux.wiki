The ipdeny.com site has lots of zone files by country. I used china as a test as their baidu bot kept visiting despite setting robots.txt rules

### Update the china zone list
    cd /etc
    rm cn.zone
    wget -P . http://www.ipdeny.com/ipblocks/data/countries/cn.zone

### Start service, remove old set, create set and add each IP address from the downloaded list into the ipset 'china'
    systemctl start ipset
    iptables --flush
    ipset destroy china # Supress error as china rule doesn't exist, have to flush firewall to destroy old china ipset and reactivating

### Rules otherwwise firewall would be open while china rules are being added, which can take a few seconds
    ipset -N china hash:net
    for i in $(cat /etc/cn.zone ); do ipset -A china $i; done
    iptables-restore < /etc/iptables.firewall.rules 

### Save set in config so on reboot it persists
    ipset save > /etc/ipset.conf

### Restore iptables
    ipset restore < /etc/ipset.conf
    iptables-restore < /etc/iptables.firewall.rules
    iptables --list
    ipset list china | wc -l
