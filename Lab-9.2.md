# Exploiting Gloin

***

 - Use **nslookup** to find the IP address
 - **nmap** shows any open ports

<img width="623" height="537" alt="image" src="https://github.com/user-attachments/assets/8d9e8b87-79b3-4195-87c2-caf76d82df82" />

***

 - use the **dirb https://10.0.5.31** command to find any open vulnerabilities

<img width="521" height="433" alt="image" src="https://github.com/user-attachments/assets/4bf43964-4401-4a43-9c9b-463bc0c4d005" />

<img width="618" height="263" alt="image" src="https://github.com/user-attachments/assets/b31a7a74-f721-4381-946f-fac9e6ddd896" />

 - Here you can see the vulnerability being a file called exam_db.db within the entrance_exam directory

***

 - admin_list shows the hashed password and admin ID needed to achieve a foothold

<img width="615" height="194" alt="image" src="https://github.com/user-attachments/assets/c4d782f7-132c-47cb-b046-37f6f17ad5ba" />

***

 - **echo "4214db3884e9cd913b49b5b44e49ae96" > hash.txt**
 - **hashcat -m 0 -a 0 hash.txt /usr/share/wordlists/rockyou.txt**
 - i used the password **Moria2Featon6** which i found

<img width="363" height="67" alt="image" src="https://github.com/user-attachments/assets/842ddf23-3834-45b8-ad21-6ed3625e9428" />

***

 - Here you can see the root flag and user flag which were shown using the **cat** command 

<img width="422" height="408" alt="image" src="https://github.com/user-attachments/assets/434b4034-9f0f-44b3-aa7c-f3ea4e1f61a2" />

***

 - I had a couple issues with this lab and had to consult a couple different people for help actually. Seraphim and Michael helped me out a little in giving me tips and how to get around some of my problems and where to look. I noticed my SQL wasn't working how I wanted it to but I think I have some issues when it comes to injection. All in all I think I got everything needed for this lab correctly though.

***

### END OF LAB