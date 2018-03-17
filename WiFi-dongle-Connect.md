### General commands to enable wifi
    ip link						<- Tells you what the “wifi dongle”/”wifi card” is called so you can use it

    ip link set wlp0s20u5 up			<- Brings the card online 
    ifconfig					<- “ip addr” or “ifconfig” will then show the card/dongle
    iw dev wlp0s20u5 scan | grep SSID		<- check what wifi routers are in range (shows very detailed wifi details)

    wpa_supplicant -D nl80211,wext -i wlp0s20u5 -B -c <(wpa_passphrase "<SSID>" "<mypassword>")

    dhcpcd wlp0s20u5				<- Although conected to network ,it hasn’t got an IP yet
    ifconfig					<- Confirm DHCP supplied a IP