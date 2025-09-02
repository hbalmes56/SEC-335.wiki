# HOST DISCOVERY

In this activity you are going to enumerate the hosts in our target network 10.0.5.0/24 using various techniques beginning with "living-off-the-land techniques" and then by adding tools to the mix.  

***

## Ping:

### Deliverable 1

 - Open Wireshark and start a capture on eth0
 - Open terminal and ping 10.0.5.21 
 - Search icmp in Wireshark to show results

***

### Deliverable 2

 - Write a one-liner script to ping IP's in the range of 10.0.5.2 - 10.0.5.50
 - Script should output a list of "up IP addresses" into a file called sweep.txt

<img width="566" height="233" alt="image" src="https://github.com/user-attachments/assets/95c6f5f7-c3a3-4af9-a9db-5fa60e360ac0" />

***

## Fping:

### Deliverable 3

 - Do the same thing with fping

<img width="517" height="239" alt="image" src="https://github.com/user-attachments/assets/58cac3a0-7fc0-45f8-8efb-eaf13016e9a9" />

***

## NMAP

### Delivable 4:

 - Use nmap's -sn switch to scan 10.0.5.21
 - Capture traffic on eth0 using Wireshark

<img width="470" height="118" alt="image" src="https://github.com/user-attachments/assets/d8ad2df9-2978-4bce-add5-4c803b7468fc" />

<img width="626" height="262" alt="image" src="https://github.com/user-attachments/assets/1ffc5242-43a7-43d0-b10a-a1b27f213df2" />

 - Different results in Wireshark shown above

### Deliverable 5

NMAP used a combination of ICMP requests/replies, ARP requests, and TCP SYN protocols to common ports. The previous tests used only ICMP echo requests and responses, so if ICMP were to be disabled, say using a firewall, then ping and fping would not have been able to detect the hosts. NMAP has a couple different methods to produce an output, so it is more effective.

### Deliverable 6

 - Write a bash one liner or script that conducts an nmap -sn scan of 10.0.5.2-50
 - Output the list of ip addresses to sweep3.txt

<img width="555" height="408" alt="image" src="https://github.com/user-attachments/assets/af4885c1-fc48-42cc-a686-b4898444ebe5" />

 - Having trouble getting rid of the Nmap scanning results

***

## Reflection

 - The only issue I was having with this lab is on Deliverable 6 and trying to get rid of the "Nmap done" output... Still working on it.
