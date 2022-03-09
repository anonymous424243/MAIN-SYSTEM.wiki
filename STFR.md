This tool allows to get the subdomains from a HTTPS website in a few seconds.
How it works? CTFR does not use neither dictionary attack nor brute-force, it just abuses of Certificate Transparency logs.

### To Start The Tool
`cd ctfr`

### To Start Scan 

`python3 ctfr.py -d starbucks.com`

### To Start Scan And Save To A File
`python3 ctfr.py -d facebook.com -o /home/shei/subdomains_fb.txt`