The ipdeny.com site has lots of zone files by country. I used china as a test as their baidu bot kept visiting despite setting robots.txt rules

### Update the china zone list
    cd /etc

    rm cn.zone

    wget -P . http://www.ipdeny.com/ipblocks/data/countries/cn.zone

### Start service, remove old set, create set and add each IP address from the downloaded list into the ipset 'china'

systemctl start ipset

iptables --flush

ipset destroy china # Supress error as china rule doesn't exist, have to flush firewall to destroy old china ipset and reactivating
### rules otherwwise firewall would be open while china rules are being added, which can take a few seconds

iptables-restore < /etc/iptables.firewall.rules 2>/dev/null

ipset -N china hash:net
echo Adding IP Block Addresses
for i in $(cat /etc/cn.zone ); do ipset -A china $i; done

### Save set in config so on reboot it persists

echo Saving ipset rules

ipset save > /etc/ipset.conf

### Restore iptables

echo Restoring iptables rules

iptables-restore < /etc/iptables.firewall.rules

iptables --list

echo Block rules added

ipset list china | wc -l
