networking-fundamentals
Networking Fundamentals
OSI Model Layers with Real-World Examples
The Open Systems Interconnection Model explains how data travels across a network. It has 7 layers.
1. Physical Layer
This layer deals with physical connections such as cables and hardware.eg
Ethernet cables
Wi-Fi signals
Network adapters
Real world. eg
When a computer sends data through an Ethernet cable to a router.
2. Data Link Layer
This layer ensures that data is transferred correctly between devices on the same network.eg
MAC addresses
Switches
Real-world eg
A switch delivering data to the correct device in a local network.
3. Network Layer
This layer determines how data travels between different networks.eg
IP addresses
Routers
Real-world eg
A router directing data packets from your home network to a website server.
4. Transport Layer
This layer ensures data is delivered reliably and in the correct order.
Protocols;
TCP
UDP
Real-world eg
TCP ensures a file downloaded from the internet arrives completely.
5. Session Layer
This layer manages sessions between applications. eg
Maintaining a login session when using a website.
Real-world eg
Staying logged into your email account.
6. Presentation Layer
This layer translates and encrypts data for applications.eg
Encryption
Data formatting
SSL/TLS
Real-world example:
When a website uses HTTPS to secure communication.
7. Application Layer
This is the layer users interact with. eg
Web browsers
Email clients
File transfer programs
Real-world example:
Opening a website using a browser.

2. Subnetting Calculation
Subnetting divides a network into smaller networks.
Example IP Range
192.168.1.0/24
Subnet mask
255.255.255.0
If we create 4 subnets, the results are:
| Subnet | Network Address | Usable Host Range             | Broadcast Address |
| 1      | 192.168.1.0     | 192.168.1.1 – 192.168.1.62    | 192.168.1.63      |
| 2      | 192.168.1.64    | 192.168.1.65 – 192.168.1.126  | 192.168.1.127     |
| 3      | 192.168.1.128   | 192.168.1.129 – 192.168.1.190 | 192.168.1.191     |
| 4      | 192.168.1.192   | 192.168.1.193 – 192.168.1.254 | 192.168.1.255     |
Subnetting calculators can be used to perform these calculations.
3. TCP/IP Protocol Suite in a Real-World Scenario eg
Loading a Web Page
When a user opens a website, the TCP/IP protocol suite works across layers.
Application Layer
The user enters a website address in the browser (for example: [www.example.com](http://www.example.com)).
Transport Layer
TCP establishes a connection with the web server and ensures reliable communication.
Internet Layer
IP determines the correct route to the destination server.
Network Access Layer
The data is transmitted through physical hardware such as Wi-Fi or Ethernet.
The server then sends the webpage data back through the same process, and the browser displays the webpage.
The OSI model helps explain how network communication works across different layers. Subnetting allows networks to be divided into smaller and more efficient segments. The TCP/IP protocol suite enables real-world internet communication, such as loading web pages, by working across multiple network layers.

