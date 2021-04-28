### Ubuntu (19.10)

  1. [Download](http://www.ubuntu.com/download) the desktop and server ISO files (AMD64).

  2. Install Ubuntu via iso into an new VM set up in VirtualBox
     - VM name pattern: tira-ubuntu-14-04-1-desktop-64bit
        - Default settings:
          - RAM: 4GB
          - CPU: 1
          - HDD: 16GB VMDK file (dynamically allocated)
        - Ubuntu settings:
          - User: administrator
          - Default PW: 2012.tira
          - English keyboard layout
          - Timezone: Europe/Berlin
          - Hostname: tira-ubuntu

  3. Install mandatory packages:
     ```bash
      ~# apt update && sudo apt-get upgrade    
      ~# apt install openssh-server
      ~# apt install lightdm
      ~# dpkg-reconfigure lightdm
      ~# apt install virtualbox-guest-dkms virtualbox-guest-utils virtualbox-guest-x11
     ```
  
  - Ubuntu Server hardwires the network adapter's MAC address which prevents
    cloning of virtual machines (i.e., the cloned VM will not be able to
    initiate the default network interface during startup since its MAC
    address changed as a result of cloning).

    To foreclose this behavior, the following commands must be executed
    in a newly installed VM to be used as TIRA template:
    ```bash
    ~# rm -f /etc/udev/rules.d/70-persistent-net.rules
    ~# ln -s /dev/null /etc/udev/rules.d/75-persistent-net-generator.rules
    ```

  - If a VM has been turned off via power off, it may fail to start again once
    rebooted. This is due to the fact that the Grub boot loader does not have a
    countdown after it failed. [Add a countdown to the boot loader](http://askubuntu.com/questions/55551/how-can-i-force-ubuntu-to-boot-on-a-stuck-boot-menu/244752#244752):
    ```bash
    ~# nano /etc/default/grub
      GRUB_TIMEOUT=10
      GRUB_RECORDFAIL_TIMEOUT=$GRUB_TIMEOUT
    ~# update-grub
    ```

  - For Ubuntu 18.04 and newer: [Install Docker](https://docs.docker.com/install/linux/docker-ce/ubuntu/)



### Fedora (24-1.2)

  1. Download the installation image [here](https://getfedora.org/)
  2. Follow the configuration as for [Ubuntu](#ubuntu-1910)
  3. Enable SSH Server:
      ```  
      ~# sudo chkconfig sshd on
      ```
  4. Adjust Grub configuration:
      ```bash
      ~# sudo yum install nano
      ~# sudo nano /etc/default/grub
         GRUB_TIMEOUT=10
         GRUB_RECORDFAIL_TIMEOUT=$GRUB_TIMEOUT
      ~# sudo grub2-mkconfig -o /boot/grub2/grub.cfg
      ```
  5. Install VirtualBox Guest Additions (the version of the installed VirtualBox)
      ```bash
      ~# sudo mount -r /dev/cdrom /media/cdrom
      ~# dnf install gcc kernel-devel kernel-headers dkms make bzip2 perl
      ~# cd /media/cdrom
      ~# sudo ./VBoxLinuxAdditions.run
      ```
  6. Install VirtualBox Guest Additions:
        ```bash
        ~# su -c 'dnf install http://download1.rpmfusion.org/free/fedora/rpmfusion-free-release-$(rpm -E %fedora).noarch.rpm http://download1.rpmfusion.org/nonfree/fedora/rpmfusion-nonfree-release-$(rpm -E %fedora).noarch.rpm'
        ~# sudo yum update
        ~# sudo dnf install VirtualBox-guest-additions kernel-devel-$(uname -r)
        ~# sudo akmods
        ~# sudo systemctl restart systemd-modules-load
        ~# sudo systemctl restart vboxservice
        ```
   
### Windows 7

  1. Install Windows 7 via iso into an new VM set up in VirtualBox
      - VM name pattern: tira-windows-7-64bit
        - Default settings:
          - RAM: 4GB
          - CPU: 1
          - HDD: 25GB VMDK file (dynamically allocated)
        - Windows settings:
          - User: administrator
          - Default PW: 2012.tira
          - English keyboard layout
          - Timezone: Europe/Berlin
          - Hostname: tira-windows

  2. Install Cygwin and install and start the openssh server

  3. Check if windows is activated (otherwise activate it, following 
    webis-in-progress/webis-organization/webis-organization-notes.txt
    
  4. Install updates

  5. Windows 7 comes with a policy that requires new user accounts to reset their
     passwords after a limited number of days. To disable this feature, follow
     the instructions given [here](https://web.archive.org/web/20160611060057/http://windows.microsoft.com/en-us/windows/change-password-policy-settings).

     In order to change the setting for "Maximum password age" to 0, which means
    unlimited as described [here](https://technet.microsoft.com/en-us/library/hh994573.aspx). 
    
  6. When a given VM already has a user account where the password expiry policy
    is active, follow the instructions [here](http://brablc.com/2012/01/30/disable-password-expiration-in-windows-7-home-premium/) and run Start > wmic as
    administrator and then enter:

      ```
     UserAccount where PasswordExpires=TRUE set PasswordExpires=FALSE
      ```
      
