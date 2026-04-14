**Command:** `gobuster dir -u http://<ip>:<port> -w /usr/share/wordlists/dirb/common.txt`

# Raw output
```gobuster dir -u http://10.129.135.127:80 -w /usr/share/wordlists/dirb/common.txt                  
===============================================================
Gobuster v3.8.2
by OJ Reeves (@TheColonial) & Christian Mehlmauer (@firefart)
===============================================================
[+] Url:                     http://10.129.135.127:80
[+] Method:                  GET
[+] Threads:                 10
[+] Wordlist:                /usr/share/wordlists/dirb/common.txt
[+] Negative Status codes:   404
[+] User Agent:              gobuster/3.8.2
[+] Timeout:                 10s
===============================================================
Starting gobuster in directory enumeration mode
===============================================================
.htaccess            (Status: 403) [Size: 279]
.hta                 (Status: 403) [Size: 279]
.htpasswd            (Status: 403) [Size: 279]
development          (Status: 301) [Size: 322] [--> http://10.129.135.127/development/]
index.html           (Status: 200) [Size: 158]
server-status        (Status: 403) [Size: 279]
Progress: 4613 / 4613 (100.00%)
===============================================================
Finished
===============================================================

```
## Result
- We got and hidden directory named **directory** under path `http://10.129.135.127/development/`
- On the hidden site **development** i found two files:
	1. **dev.txt**
	2. **j.txt** 
		