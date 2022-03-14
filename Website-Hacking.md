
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

# wpscan
**WPScan is a free, for non-commercial use, black box WordPress security scanner written for security professionals**

### How To Do A Basic Scan
`wpscan --url (URL)`

# dir buster
**DirBuster is a multi threaded java application designed to brute force directories and files names on web/application servers. Often is the case now of what looks like a web server in a state of default installation is actually not, and has pages and applications hidden within. DirBuster attempts to find these.**

**However tools of this nature are often as only good as the directory and file list they come with. A different approach was taken to generating this. The list was generated from scratch, by crawling the Internet and collecting the directory and files that are actually used by developers! DirBuster comes a total of 9 different lists, this makes DirBuster extremely effective at finding those hidden files and directories. And if that was not enough DirBuster also has the option to perform a pure brute force, which leaves the hidden directories and files nowhere to hide.**

### To Start GUI
`sudo dirbuster`
# slowloris
**Slowloris is basically an HTTP Denial of Service attack that affects threaded servers. It works like this:**

**We start making lots of HTTP requests. We send headers periodically (every ~15 seconds) to keep the connections open. We never close the connection unless the server does so. If the server closes a connection, we create a new one keep doing the same thing. This exhausts the servers thread pool and the server can't reply to other people.**

### To Attack Website
`sudo slowloris example.com`



Simple HTTP GET based test
In this simple test we will use a standard HTTP GET based request against a URI with a parameter (?id=5). This will test different SQL injection methods against the id parameter.

sudo sqlmap -u http://mytestsite.com/page.php?id=5

# uniscan
**Uniscan is a simple Remote File Include, Local File Include and Remote Command Execution vulnerability scanner. It’s a very simple yet quite powerful tool to scan website for vulnerabilities in Kali Linux (or any Linux as a matter of fact). It does the job fast and without hassle. You don’t need too much experience to run it, but you might need a good Internet connection and a very long time.**

**Uniscan got a text or CLI based scanner and a Graphical interface. You can use either but I found CLI to be somewhat faster. But I could be wrong.**

### uniscan gui
`sudo uniscan-gui`

### scan website
`uniscan -u (URL) -qd`

### full scan
`uniscan -u (website) -bqdw`

