# OpenVPN

OpenVPN is an open source software used as a virtual private network solution to secure traffic and connections between otherwise disconnected networks. 

OpenVPN is a tunneling protocol that uses the SSL encryption protocol and the AES-256 algorithm 

Some factors that helped determine the use of OpenVPN:

- Control 
  - Users and administrators have a high degree of control over the VPN to configure settings as needed. It is set up to work with endpoints with dynamic addresses and networks over NAT
- Flexibility
  - Static or dynamic keys
  - Any cipher size
  - Scalable
- Security
  - Encryption using SSL and AES-256
  - OpenSSL authentication

Firewall Rules:

- LAN-to-DMZ destination address 172.16.50.4 port 1194 protocol udp

- WAN-to-DMZ destination address 172.16.50.4 port 1194 protocol udp

- nat rule 40 port 1194, interface eth0, udp, 172.16.50.4

- // Rule 999 to allow jump to talk with the internet, Note: delete this after the script is run
  
  - set firewall name DMZ-to-WAN rule 999 action accept
  
  - set firewall name DMZ-to-WAN rule 999 source address 172.16.50.4 

First we curl the openvpn installation script. Then you will need to change it to be executable and run the script.

<img title="" src="https://lh7-us.googleusercontent.com/zEfgYptWSmKGJwdeUUgg2urIeZYRCsUoYqrOqccHTQiBECYAWbNQVBMhed5eaRPNc_r_jDLMWZkI6Usb85C1CxwBjshlxW9J_XBDgzcNEKpWPqa79GVud54XxMjt5zHNdThcK_W8VvuA8OBkbjbWSQ" alt="" width="537" data-align="center">

The first time you run the script above it will install OpenVPN, any time you run the script after it will prompt you with the following options. This is used to manage clients. You can add a user using the option 1 and decide to use a passwordless or password for the client. This will generate an openVPN profile that can be integrated with clients in order to connect to the VPN. 

<img title="" src="https://lh7-us.googleusercontent.com/CC_zu-X1thPfKV9VWp8oQnqf1kgmoyjRbNrGu3lN3AGka5pMq_PobM3I3GBndg8fhnQLzCnGtvIiL8sbJCZMJUhr266fIk7_HHFKrLbQKM9UUmfqe8gCvTTSe5W21P7csx0RQ4o58FcF9l3iXJfiGA" alt="" width="542" data-align="center">

This file will need to be moved to whatever host will be connecting to the VPN. In our case it was transferred using scp and then a google drive share.

<img title="" src="https://lh7-us.googleusercontent.com/LxExQDiQVq0DcZ1OXHk-9WnM2O3oLTHEmnemdM2fdUoiIdXcV32-2wP5fZYxjljHCbsiEBGllG9ppmpLD-bBeQbo1oEhXAnPNRyvYip3wPdWRMSraMbOTAu_0ar3bYJiev-NlWlfNBS6Ohc7UPoZyg" alt="" width="394" data-align="center">

The following screenshot shows the client configuration of a host connecting to the VPN inside of our network. In our configuration we set the remote host to 172.16.50.4 - the address of the JUMP box.

<img title="" src="https://lh7-us.googleusercontent.com/_kvjYLC7V_0biSrp0kvifrZOK0A6v_WbzcMbdkhOK14awB69JRMsNKv3OuQtXpfFY3KO0rsRrMXXDKgmbOx3AJfbGq8b0prAR3AF57NBc_EzMF2wBP8QBuQSKLgAC8b3zmbR-ljJNMiMGlpfBQKyVA" alt="" width="371" data-align="center">

The following screenshots show importing a profile into the OpenVPN connect client. This is done by uploading the file, entering the password, and connecting to the client. When it is successfully connected it will show bytes in and out in addition to the assigned private IP and server IP.

<img title="" src="https://lh7-us.googleusercontent.com/hayo6FAdVW83C--Xjg7ZK0-EY-MtI_lh4Rh3l8komaTK6shDrhc7OeVDfu6f94ejwUbDDT72L2XMi97uLHss-TDo_3GJirgysRkw3oDVbeTXdtD2OjX3VFo__igQXkHbZ3VT_WKKt6pVQL7Gl8L9eQ" alt="" width="173" data-align="inline"><img title="" src="https://lh7-us.googleusercontent.com/ANfW0zOzMnehhfVnH68hhNWegubvhe0Ci1CMxbDbAKKVDqUySu-JlwXbwEr80vPcWd3ayM95RTIwd5WFkUAsPVEU2mnwLfbORbpU9kzTSim9U9nW3uuWCGtfwjGX84OOULFhQsZaI3mGU7s-au2ixA" alt="" width="180" data-align="inline"><img title="" src="https://lh7-us.googleusercontent.com/uFGaIjEKphVBy5Y3RAVlQXaptQUcMhUsZbLEm5JC1PuSIvjXjrHONpww1PyuUd-qv3_0h3Z1Roi8TK5Hend9Z1pXAGKPuE_j4JmqPa4SMxDm6UbEcn5KXDy9RZMNXfMqHsSNlYoomD14MVJuv6MFVg" alt="" width="197" data-align="inline">
