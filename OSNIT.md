# phoneinfoga
### to scan a phone number
`phoneinfoga scan -n (phone number)`

### Launching the server
**PhoneInfoga integrates a REST API along with a web client that you can deploy anywhere. The API has been written in Go and web client in Vue.js. The application is stateless, so it doesn't require any persistent storage.**

`phoneinfoga serve`

`phoneinfoga serve -p 8080`
### server address
`http://localhost:8080/`

# twint 
### Scrape all the Tweets of a user (doesn't include retweets but includes replies).
`twint -u username`

### Scrape all Tweets from the user's timeline containing pineapple.
`twint -u username -s (word)`

### Collect every Tweet containing pineapple from everyone's Tweets.
twint -s (word)

### Collect Tweets that were tweeted before 2014.
`twint -u username --year 2014 `

### Collect Tweets that were tweeted since 2015-12-20 20:30:15.
`twint -u username --since YYYY-MM-DD HH:MM:SS`

### Scrape Tweets and save to file.txt
`twint -u username -o file.txt`

### Scrape Tweets and save as a csv file.
`twint -u username -o file.csv --csv `

### Show Tweets that might have phone numbers or email addresses.
`twint -u username --email --phone`

### Display Tweets by verified users that Tweeted about Donald Trump.
`twint -s "Donald Trump" --verified`

### Scrape Tweets from a radius of 1km around a place in Paris and export them to a csv file.
`twint -g="48.880048,2.385939,1km" -o file.csv --csv `

### Output Tweets to Elasticsearch
`twint -u username -es localhost:9200 `

### Scrape Tweets and save as a json file.
`twint -u username -o file.json --json `

### Save Tweets to a SQLite database.
`twint -u username --database tweets.db `

### Scrape a Twitter user's followers.
`twint -u username --followers `

### Scrape who a Twitter user follows.
`twint -u username --following `

### Collect all the Tweets a user has favorited (gathers ~3200 tweet).
`twint -u username --favorites `

### Collect full user information a person follows
`twint -u username --following --user-full `

### Use an effective method to gather Tweets from a user's profile (Gathers ~3200 Tweets, including retweets & replies).
`twint -u username --timeline `

### Use a quick method to gather the last 900 Tweets (that includes retweets) from a user's profile.
`twint -u username --retweets `

### Resume a search starting from the last saved scroll-id.
`twint -u username --resume resume_file.txt `

# sherlock
### scan username 
`sherlock username`

# whois
### scan a website 
`whois (website)`

# trace IP
### trace my IP
`trace -m `
### trace targets IP
`trace -t (IP ADDRESS)`

# is-up
`is-up (website)`

# cmseek

**CMSeeK is a security scanner for content management systems (CMS). It can perform a wide range of functions starting from the detection of the CMS, up to vulnerability scanning. The tool claims to support over 100 different CMS tools, with extensive support for the commonly used ones like Drupal, Joomla, and WordPress.**

`sudo cmseek -u (website)`

# whatweb

**WhatWeb identifies websites. It recognises web technologies including content management systems (CMS), blogging platforms, statistic/analytics packages, JavaScript libraries, web servers, and embedded devices. WhatWeb has over 900 plugins, each to recognise something different.**

`whatweb (website)`

# dnsenum

**To Discover Records From A Domain**

`dnsenum (DOMAIN NAME)`

# dnsmap
**Gathers phone numbers, contacts, and other subdomain connected to this domain**

`dnsmap (DOMAIN)`

# dnstracer

**determines where a given Domain Name Server (DNS) gets its information from for a given hostname.**

`dnstracer domain name`

# lbd
**detect if a given domain uses DNS and/or HTTP load balancing.**

`lbd (DOMAIN)`

# hping3
**hping3 is a network tool able to send custom ICMP/UDP/TCP packets and to display target replies like ping does with ICMP replies**

`hping3 domain or IP -parameter`

# google dorking  

**Google hacking, also named Google dorking, is a hacker technique that uses Google Search and other Google applications to find security holes in the configuration and computer code that websites are using. Google dorking could also be used for OSINT.**

### Search for documents on popular clouds

`site:drive.google.com <searchterm>`

`site:dl.dropbox.com <searchterm>`

`site:s3.amazonaws.com <searchterm>`

`site:onedrive.live.com <searchterm>`

`site:cryptome.org <searchterm>`

# infoga
**Infoga is a tool gathering email accounts informations (ip,hostname,country,...) from different public source (search engines, pgp key servers and shodan) and check if emails was leaked using haveibeenpwned.com API. Is a really simple tool, but very effective for the early stages of a penetration test or just to know the visibility of your company in the Internet.**

### To Start Infoga
`cd Infoga`

### To Start Basic Scan
`sudo python3 infoga.py --domain (DOMAIN) -v 3`
