# Password Guessing

***

Last week, during an exploit demonstration, we performed a hydra attack against the samwise account on cupcake. This week, we will extend this sort of informed guessing attack against another target. Trying to acquire easy to guess usernames/passwords is often the first step in the exploitation stage. This is different from brute-force attempts which can be very processor-intensive, take a very long time and may not yield results.

***

## NSLookup

 - nslookup 10.0.5.21 10.0.5.22 to get the hostname from the shire DNS server

<img width="310" height="47" alt="{5F7B5E08-1F10-4EC9-B42C-F0B314E1CD29}" src="https://github.com/user-attachments/assets/2886c691-a04d-4c6a-814c-d6756df82679" />

***

## Hacking the Shire Staff

 - use **cewl**

`cewl -http://10.0.5.21/bios/samwise -w samwise_wordlist.txt`

`cewl -http://10.0.5.21/bios/frodo -w frodo_wordlist.txt`

`cewl -http://10.0.5.21/bios/pippin -w pippin_wordlist.txt`

`cewl -http://10.0.5.21/bios/bilbo -w bilbo_wordlist.txt`

 - to spider all subsites

`cewl -d 1 http://10.0.5.21/bios -w bios_wordlist.txt`

***

 - rsmangler is a tool that takes wordlists and "mangles" them by adding, leet speak, numbers, years, mix case, special characters and various other flags.

`rsmangler --min 9 --max 12 --file frodo.txt --output frodo_mangled.txt`

`rsmangler --min 9 --max 12 --file samwise.txt --output samwise_mangled.txt`

`rsmangler --min 9 --max 12 --file bilbo.txt --output bilbo_mangled.txt`

`rsmangler --min 9 --max 12 --file pippin.txt --output pippin_mangled.txt`

***

## Password Guessing

 - Used command sudo nmap -sV -p- 10.0.5.21

<img width="499" height="172" alt="{39EC9A63-23C5-4BFC-8497-F976A5F4C872}" src="https://github.com/user-attachments/assets/852ced92-a038-4c01-9217-27533a132392" />

 - -r flag to disable recursion

<img width="281" height="323" alt="{941DF869-D4FA-4CBD-A52C-45D0FE8B2313}" src="https://github.com/user-attachments/assets/b3332693-7cdb-4100-b0b0-93ef6826af9a" />

***

## Passwords

| Username | Password | Service |
| :------- | :------: | -------: |
| bilbo | Rivendell107 | http |
| bilbo.baggins | Frodo2013 | ssh |
| frodo | 1Brandywine | http |
frodo.baggins | Strider2020 | ssh |
| pippin | adminPippin | http |
| peregrin.took | 28Peregrin | ssh |
| samwise | RosieRosie | http |
| samwise.gamgee | Mallorn79 | ssh |