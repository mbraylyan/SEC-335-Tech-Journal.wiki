## The Lab

* This lab involves breaking into a Kali system, but modifying the root user's password, the steps follow below.<br> 

</br> * To complete this lab, we'll be entering single-user mode.
* Begin by restarting the system, and hitting the spacebar as the system powers up. This should open a menu with 2 options. 
* Select the top option, ``KALI GNU/Linux`` by pressing ``E``.
* From this point, we'll be attempting to modify the settings to allow us to set the root password.
* Next, find the line that has ``Linux`` in it, and scroll to the end. Append the follow to that line:
* ``single`` - signifies single-user mode.
* ``init=/bin/bash`` - tells the system to start ``/bin/bash`` in single-user mode.
* Next save and quit with ``ctrl+X``and let the system boot up.
* This should put you into a root prompt in read only. We need to remount it to allow for read and write.
* Type the following command: ``mount -rw -o remount /``
* Next change your password (``passwd``)
