# Metasploit-for-reconnaissance
# Metasploit
Metasploit for reconnaissance in pentesting

# AIM:

To get introduced to Metasploit Framework and to  perform reconnaissance  in pentesting .

## DESIGN STEPS:

### Step 1:

Install kali linux either in partition or virtual box or in live mode

### Step 2:

Investigate on the various categories of tools as follows:

### Step 3:

Open terminal and try execute some kali linux commands

## EXECUTION STEPS AND ITS OUTPUT:

Find out the ip address of the attackers system
## OUTPUT:
<img width="873" height="602" alt="Screenshot 2026-12-08 082105" src="https://github.com/user-attachments/assets/e9d98d09-174b-47c8-bc6a-b5dfda17384e" />


Invoke msfconsole:
## OUTPUT:


Type help or a question mark "?" to see the list of all available commands you can use inside msfconsole.

<img width="627" height="422" alt="image" src="https://github.com/user-attachments/assets/4e169dcd-3a23-49e3-80dd-92b40e91469b" />



Port Scanning:
Following command is executed for scanning the systems on our local area network with a TCP scan (-sT) looking for open ports between 1 and 1000 (-p1-1000).
msf >  nmap -sT 192.168.1810/24 -p1-1000  (Replace with appropriate IP Address)
## OUTPUT:
 <img width="932" height="308" alt="image" src="https://github.com/user-attachments/assets/b5992dd1-8e74-405d-b7d3-9ecac30dd684" />


step4:
use the db-nmap command to scan and save the results into Metasploit's postgresql attached database. In that way, you can use those results in the exploitation stage later.

scan the targets with the command db_nmap as follows.
msf > db_nmap 192.168.181.0/24
## OUTPUT:

<img width="925" height="495" alt="image" src="https://github.com/user-attachments/assets/8208fc1f-d4b8-4ebc-8f73-bdf0646242c0" />


Metasploit has a multitude of scanning modules built in. If we open another terminal, we can navigate to Metasploit's auxiliary modules and list all the scanner modules.
cd /usr/share /metasploit-framework/modules/auxiliary
kali > ls -l
## OUTPUT:

<img width="778" height="376" alt="image" src="https://github.com/user-attachments/assets/1e43f744-4242-468c-a585-b7e6ee675299" />


Search is a powerful command in Metasploit that you can use to find what you want to locate. 
msf >search name:Microsoft type:exploit
## OUTPUT:

<img width="1037" height="466" alt="image" src="https://github.com/user-attachments/assets/0360a283-0e5a-40de-8459-f61b94a22b17" />


The info command provides information regarding a module or platform,

Before beginning, set up the Metasploit database by starting the PostgreSQL server and initialize msfconsole database as follows:
systemctl start postgresql
msfdb init
## OUTPUT:

<img width="1046" height="830" alt="image" src="https://github.com/user-attachments/assets/e1ceea34-09fc-44a8-aad6-a7f3c1286767" />



## MYSQL ENUMERATION
Find the IP address of the Metasploitable machine first. Then, use the db_nmap command in msfconsole with Nmap flags to scan the MySQL database at 3306 port.
db_nmap -sV -sC -p 3306 <metasploitable_ip_address>

## OUTPUT:
 <img width="1041" height="237" alt="image" src="https://github.com/user-attachments/assets/044d5fe2-ca0a-4d6b-a841-d41d6519b89a" />

Use the search option to look for an auxiliary module to scan and enumerate the MySQL database.
search type:auxiliary mysql
## OUTPUT:
<img width="1036" height="437" alt="image" src="https://github.com/user-attachments/assets/19d77f71-f442-48cc-b6fa-b2168e9f3f1a" />


use the auxiliary/scanner/mysql/mysql_version module by typing the module name or associated number to scan MySQL version details.
use 11
Or:
use auxiliary/scanner/mysql/mysql_version
## OUTPUT:

<img width="1013" height="340" alt="image" src="https://github.com/user-attachments/assets/c4862caf-c1e3-4967-8663-ca16cd931ab8" />



Use the set rhosts command to set the parameter and run the module, as follows:
## OUTPUT:

<img width="787" height="90" alt="image" src="https://github.com/user-attachments/assets/8b2ee6fe-1d03-49dc-84c6-dae8decea947" />


After scanning, you can also brute force MySQL root account via Metasploit's auxiliary(scanner/mysql/mysql_login) module.
## OUTPUT:

<img width="1045" height="506" alt="image" src="https://github.com/user-attachments/assets/26e0e9df-b7b3-466a-8c85-634ca90d1df3" />



set the PASS_FILE parameter to the wordlist path available inside /usr/share/wordlists:
set PASS_FILE /usr/share/wordlistss/rockyou.txt
Then, specify the IP address of the target machine with the RHOSTS command.
set RHOSTS <metasploitable-ip-address>
Set BLANK_PASSWORDS to true in case there is no password set for the root account.
set BLANK_PASSWORDS true
## OUTPUT:



<img width="970" height="181" alt="image" src="https://github.com/user-attachments/assets/71279c86-dfdd-4604-97ce-71739f4ba143" />



## RESULT:
The Metasploit framework for reconnaissance is  examined successfully
