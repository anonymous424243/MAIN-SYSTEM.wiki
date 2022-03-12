### Simple HTTP GET based test
**In this simple test we will use a standard HTTP GET based request against a URI with a parameter (?id=5). This will test different SQL injection methods against the id parameter.**

`sudo sqlmap -u http://mytestsite.com/page.php?id=5`

# uniscan
**Uniscan is a simple Remote File Include, Local File Include and Remote Command Execution vulnerability scanner. It’s a very simple yet quite powerful tool to scan website for vulnerabilities in Kali Linux (or any Linux as a matter of fact). It does the job fast and without hassle. You don’t need too much experience to run it, but you might need a good Internet connection and a very long time.**

Uniscan got a text or CLI based scanner and a Graphical interface. You can use either but I found CLI to be somewhat faster. But I could be wrong.

### uniscan gui
`sudo uniscan-gui`

### scan website
`uniscan -u (URL) -qd`

### full scan 
`uniscan -u (website) -bqdw`