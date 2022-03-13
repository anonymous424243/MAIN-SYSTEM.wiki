# CYBER GHOST
### To Connect Quick
`sudo cyberghostvpn --traffic --country-code (country code) --connect`

### to view list of country connections
`sudo cyberghostvpn --traffic --country-code`

### To View Server Locations Within A Country
`sudo cyberghostvpn --traffic --country-code (COUNTRY CODE)`

### To View All Server In The City
`sudo cyberghostvpn --traffic --country-code (COUNTRY CODE) --city "(CITY NAME)`

### To Connect To The Server
`sudo cyberghostvpn --traffic --country-code (COUNTRY CODE) --city "New York" --server (SERVER NAME) --connect`

### Connect using wireguard
`sudo cyberghostvpn --country-code --wireguard --connect`

# default name server
`nameserver 8.8.8.8`

# scan network for devices
`sudo arp-scan --interface=(INTERFACE) --localnet`


# check ips connected to linux server 
 `netstat -ntu|awk '{print }'|cut -d: -f1 -s|sort|uniq -c|sort -nk1 -r`