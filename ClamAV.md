### To Scan A File
`clamscan path/to/file`

### Scan all files recursively in a specific directory
`clamscan -r path/to/directory`

### Find Dup Files
`rdfind /home/user`

### replace them with hard links.
`sudo rdfind -makehardlinks true /home/`

Delete the duplicates
`sudo rdfind -deleteduplicates true /home/`

### Man Pages
man rdfind 