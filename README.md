# CyberOperationsIFinal
This holds the instructions for setting up the demo environment for my Cyber Operations I final. I wanted to include the OVA, but it is significantly too large.\

Step 1:\
  Setup a new kali virtual machine in the hypervisor of your choice.\
\
Step 2:\

  Remove all sudo permissions for your user account:\
    1) sudo su\
    2) passwd (to switch the root password to something you know and to something different than the user account.)\
    3) sudo deluser kali sudo (remove kali from sudo group)\
    4) You may have to do delete the user from the actual sudoers files depending on versions. I will leave that up to the reader to solve. It is fairly simple.\
    \
  Install the necessary tools:\
    1) apt update \
    2) apt upgrade (to ensure no other vulns could be contaminating output)\
    3) apt install docker.io\
    4) systemctl enable docker\
    5) usermod -aG  docker kali (add kali to the docker group)\
    \
  Verify setup:\
    1) log out of the current session\
    2) Log back in as kali\
    3) open a terminal and run sudo -l to confirm sudo permissions\
    4) run docker ps to confirm docker usability\
You should be set up and ready to conduct the demo at this point. Merely follow the commands outlined in that document.
