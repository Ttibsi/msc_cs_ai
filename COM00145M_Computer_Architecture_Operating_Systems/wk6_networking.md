# Week 6 - Network Concepts and Technology

* Demonstrate understanding of the basic aspects of a computer network, its components, and their principles of operation, including being able to evaluate network performance characteristics.
* Show appreciation of how networked systems cooperate to achieve tasks involving local and remote computer systems, and the potential for such systems to simplify or improve the economy of resources in relevant situations.

### Lesson 1 - Network Basics
LAN - Local Area Network
WAN - Wide Area Network
Virtualisation - Sharing computer resources within a remote server. Often each
    user will have access to their own isolated environment too.

OSI Model - defined a network as having a number of layers referring to the hardware
    and software required to achieve a network.

    * Transport layer - ensures that rather than a single layer, multiple data flows
        can exist.
    * Network Layer- where packets are sent and recieved, on behalf of instances
        of the session layer

TCP/IP stack - First created in 1974, evolved to be one of te primary mediums
    of modern computer networking.

Encryption can happen at multiple layers of the OSI model - if the application
itself does some encryption, that's considered end-to-end.

At it's simplest form, a network acts similarly as a bus, with nodes attached
to the same signal. One downside to this is that the nodes are competing for
the same resources.

Bridge - a network component used to connect two networks or buses together.
    - Can also be used to split a network into Segments for performance purposes.
    - Bridges can have more than 2 networks.
        - "multi-port" bridges are more commonly known as Switches or Hubs

hub - recieves packets on any incoming port and sends them to all other ports
switch - acts as an interchange between 3+ segments
    - multiple switches can connect the same segments in a form of redundancy

    - "multicast address" is a form of address a sender node gives to a switch
    to route packets to multiple reciever devices at once

Routing - the process network hardware uses to decide which network path traffic
    should be sent down.
    - A dedicated router is designedto connect a LAN to a larger system

Client-Server architecture
    - When a client machine needs a resource, it sends a request to the server
    - the server interprets the request and issues a response based on what action was taken

Each ethernet adapter has a globally-unique 48-bit address that is stored in
non-volatile memory on the adapter

# Lesson 2 - Getting Connected
MAC address - Media Access Control address
    - assigned by the manufacturer to every network card and wifi controller
    - six pairs of hex numbers, 256^6 possible unique codes

IP address - dynamic identifier
    - 256^4 possible addresses
    - made up of 4 parts o 8-bit numberical fields
    - Assigned by internet providers
    - stored in a globally accessible database - DNS
        - DNS - Domain Name Server
        - Translates a domain name into an IP address
    - Machines may be assigned IPs independantly within a LAN

Certain IP ranges are reserved for internal/LAN use only:
    - 10.x.x.x
    - 172.16.x.x
    - 192.168.x.x

When a new machine is connected to a local network, DHCP sets the
new internal/LAN IP
    DHCP = Dynamic Host Configuration Protocol

Network services rely on a few protocols to communicate over
* SSH
* FTP
* HTTP
* SMTP - Simple Main Transfer Protocol, used for emails
* POP - Post office protocol, used for emails
* CGI - Common Gateway Interface, a mechanism by which servers exchange data
* X11 - essential for remote GUI windowing

Sockets - a communication approach
    - a server has a socket ID assigned when it starts a connection
    - A client also has a socket ID assigned, when it attempts to link to a server
    - very similar to pipes, but over an IP network
    - All sockets up to 1023 are reserved for specific purposes

Distributed system - the functionality of an application is spread across multiple systems

IP Addresses:
* TCP is a protocol that builds on IP addresses to provide bidirectional connections
* Internet hosts can have different host byte orders (big/little endian)
    * `htonl`/`htons` - host to network long/short
    * `ntohl`/`ntohs` - network to host long/short

