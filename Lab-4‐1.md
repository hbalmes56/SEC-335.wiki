# Exploiting Cupcake

***

## Active Recon

 - Provide a screenshot of your team's version detection scan(s).

<img width="612" height="167" alt="image" src="https://github.com/user-attachments/assets/389d044e-f470-4e7e-b48a-a4b427d9fd94" />

 - Port 22 - SSH with OpenSSH version 5.3 running
 - Port 80 - web server with apache httpd running on CentOS version 2.2.15

 - The apache server is an older version that was released on March 6, 2010 and it runs on CentOS. AlmaLinux and Rocky Linux are community-driven options that are very similar to CentOS.

 - https://lists.apache.org/thread/7lw0j6023cfk35fy14q2f9tbgyn6lpmj
 - https://www.redhat.com/en/topics/linux/centos-alternatives#:~:text=But%20those%20derivatives%20are%20based%20on%20very,like%20pricing%2C%20use%20cases%2C%20and%20commercial%20support. 

 - The OpenSSH service, specifically the 5.3 version, was released on 10/01/2009 and some variants that are very similar to it would be PuTTY or Dropbear SSH. 

 - https://news.ycombinator.com/item?id=17763129#:~:text=Dropbear%20SSH%2C%20a%20lightweight%20alternative,of%20MTP%2C%20I%20am%20indebted. 
 - https://www.openssh.com/txt/release-5.3 

***

 - **Known vulnerabilities for OpenSSH:**
 - CVE-2010-4478 – Remote DoS via crafted requests
 - CVE-2016-6515 – Information disclosure

 - **Known vulnerabilities for Apache httpd 2.2.15**
 - CVE-2011-3192 – Apache Range header DoS
 - CVE-2012-0053 – Integer overflow in mod_proxy_ajp
 - CVE-2017-3167 / CVE-2017-3169 – Authentication bypass & remote code execution in Apache 2.2.x
 - CVE-2017-9798 (“Optionsbleed”) – Leak of server memory contents

***

 - grep -i ‘samwise’ rockyou.txt > passwords.txt

<img width="458" height="479" alt="image" src="https://github.com/user-attachments/assets/31120e5d-8760-4dc0-97a1-bbd02e180fbb" />

