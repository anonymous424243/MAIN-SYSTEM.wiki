
# drupal
### To Scan A Website
`sudo docker run --rm droope/droopescan scan drupal -u (url)`

# HTTRACK
### To Start HTTRACK GUI
`httrack`

### To Clone A Website
`httrack http://SITE_URL -O LOCALDIRECTORY`

# whatweb
### To Scan Website With Whatweb
`sudo whatweb (website)`

# urlcrazy
**Simple Usage**
**With default options, URLCrazy will check over 2000 typo variants for google.com.**

`urlcrazy google.com`


# nuclei
**Nuclei is used to send requests across targets based on a template, leading to zero false positives and providing fast scanning on a large number of hosts. Nuclei offers scanning for a variety of protocols, including TCP, DNS, HTTP, SSL, File, Whois, Websocket, Headless etc. With powerful and flexible templating, Nuclei can be used to model all kinds of security checks.**

### To Start Tool
`nuclei -u https://example.com`

### wpscan
**WPScan is a free, for non-commercial use, black box WordPress security scanner written for security professionals**

### How To Do A Basic Scan
`wpscan --url (URL)`