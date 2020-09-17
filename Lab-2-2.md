### Lab 2-2 NMAP-timing and port options
Commands to remember 

-Pn: No ping. Every IP specified is scanned for open ports

-sS: TCP SYN scan. SYN packets are sent to ports specified. Open ports cause the host to respond with SYN/ACK while closed ports respond with RST.

-T5: Insane speed

-iL: Targets a file to read from

-sV: Service version

-p: Port specification

-O: OS detection (requires sudo)

fping - can ping more than 1 more than one device at a time and doesn't have to wait for a reply to move onto the next. -g. With this flag, someone can specify an IP and netmask and fping will generate a target list by pinging every IP on the subnet