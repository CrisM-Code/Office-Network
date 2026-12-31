# Office Network Design

This is my Office Network Design project 


<img width="1341" height="815" alt="image" src="https://github.com/user-attachments/assets/75135f02-a8da-4dc3-b255-4fb0562e305f" />

## Configuring the Router

Here are the commands that I used to configure R1: 


![alt text](image.png)


## Configuring the Switches
![alt text](image-1.png)
I forgot to add the Default Gateway in the command so I added the correct one to each switch using: 
- config t
- ip default-gateway 192.168.x.1
- end
- copy running-config startup-config
- exit

## Configuring the Firewall
### To configure the ASA 5506-X Firewall, I entered these conmmands on R1:
- enable
- configure terminal
- interface fastEthernet0/0
- ip address 10.0.0.1 255.255.255.252
- no shutdown
- exit
- ip route 192.168.1.0 255.255.255.0 10.0.0.2
\
### Then, I entered these commands to configure the firewall:
- enable
- configure terminal
- interface gigabitEthernet1/1
- nameif outside
- security-level 0
- ip address 10.0.0.2 255.255.255.252
- no shutdown
- interface gigabitEthernet1/2
- nameif inside
- security-level 100
- ip address 192.168.1.1 255.255.255.0
- no shutdown
- exit
- route outside 0.0.0.0 0.0.0.0 10.0.0.1
\
### I then setup the ASA access rules:
- access-list OUTSIDE_IN extended permit ip 192.168.2.0 255.255.255.0 host 192.168.1.100
- access-list OUTSIDE_IN extended permit tcp 192.168.4.0 255.255.255.0 host 192.168.1.100 eq 80
- access-list OUTSIDE_IN extended permit tcp 192.168.4.0 255.255.255.0 host 192.168.1.100 eq 443
- access-group OUTSIDE_IN in interface outside
\
### Going back to R1:
- access-list 100 deny ip 192.168.3.0 0.0.0.255 192.168.2.0 0.0.0.255
- access-list 100 deny ip 192.168.3.0 0.0.0.255 192.168.4.0 0.0.0.255
- access-list 100 permit ip any any
- interface fastEthernet1/0
- ip access-group 100 in

## Last Steps

I forgot to save the settings for the ASA Firewall configuration so I ran "write memory" in the terminal to save the setting if the firewall is restarted. 

# What I've Learned
1. How to secure networking devices using passwords and encrypting the password file no the device
2. How to set up subnets on a network using switches
3. How to use Cisco CLI commands using Cisco Packet Tracer

This project has taught me valuable skills when setting up a secure network. I learned how to configure and secure networking devices on a network using Cisco CLI commands.

