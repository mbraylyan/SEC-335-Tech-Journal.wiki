### Notes

* Metasploit is a powerful tool used to automatically exploit vulnerabilities based on parameters inputted by the user.

* The important commands and parameters are as follows:

* ``msfconsole`` - opens Metasploit
* ``search ____`` - used to search for exploits
* ``info ____`` - used to display information about an exploit from the results of a ``search``
* ``use ____`` - used to select an exploit
* ``options`` - used to show adjustable options for the selected exploit, and the current set options
* ``set ____`` - used to run any of the commands below (ex - ``set USER faceface`` will set the targetted user to "faceface")
  * ``USER ____`` - used to input a user for the exploit
  * ``PASSWORD ____`` - used to input a password for the exploit
  * ``RHOST ____`` - used to input a target host for the exploit
  * ``TARGETURI ____`` - used to input the targetted URI
  * ``LHOST ____`` - sets the localhost
  * ``LPORT ____`` - sets the listening port
* ``exploit`` - runs the exploit with the selected parameters
* ``sessions -i`` - displays running Metasploit sessions. Appending the session ID will allow the user to enter one of the sessions (ex ``sessions -i 1`` will enter session 1)

## Payloads

* Metasploit also requires payloads to run. Metasploit usually selects what it believes to be the most fitting payload for the exploit, but it can be manually set and adjusted with ``set payload ____``