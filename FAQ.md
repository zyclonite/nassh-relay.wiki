# FAQ
### How to prevent idle connections to timeout?
* Tweak the tcp timeout settings or your nassh-relay instance, your reverse proxy and/or your firewall
* Use "ssh arguments" in the secure-shell extension and configure keep-alive `-o ServerAliveInterval=30`