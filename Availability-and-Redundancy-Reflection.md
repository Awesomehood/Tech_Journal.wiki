## Availability and Redundancy Security Reflection

**1st problem - My traffic inside my network is not secure**

* There's no encryption or secondary authorization on any of the data passing through my network, so if anyone was listening in on it or poking around they would be able to get that data. Setting some configuration changes, getting some authorization or key system set up would fix that issue. 

**2nd problem - standard ports / un-updated services**

* I am using the standard port numbers for services which leaves them vulnerable to attackers who are scanning my network and know what they are looking at, the same goes for service versions as I do not keep track of what version they are on and if that version has a vulnerability. Changing my port numbers to be non-default to hide them and maintaining the security of my services would fix this issue. 

**3rd Problem - my web pages are not very secure**

* I have HTTP on my webpages and that is not the security standard of current times, among other further problems, not having the "S" in HTTPS seems like too big of a red flag if I wanted to keep my network and websites secure. The solution would be implementing HTTPS and using that instead.    