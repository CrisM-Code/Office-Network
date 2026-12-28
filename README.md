## Office Network Design

This is my Office Network Design project 
# Configuring the Router
Here are the commands that I used to configure R1: 


![alt text](image.png)


# Configuring the Switches
![alt text](image-1.png)
I forgot to add the Default Gateway in the command so I added the correct one to each switch using: 
- config t
- ip default-gateway 192.168.x.1
- end
- copy running-config startup-config
- exit
