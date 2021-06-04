### Ubuntu 20.04 Server

  1. Download the [Ubuntu Server .iso file](https://releases.ubuntu.com/20.04.2/ubuntu-20.04.2-live-server-amd64.iso)

  2. Use the downloaded .iso to create a new VM in VirtualBox
     - VM name pattern: tira-ubuntu-20-04-server-64bit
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
      ~# apt install virtualbox-guest-dkms virtualbox-guest-utils virtualbox-guest-x11

<!--      ~# apt install lightdm -->
<!--      ~# dpkg-reconfigure lightdm -->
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

  - Install Docker:
```bash
 ~# curl -fsSL https://get.docker.com -o get-docker.sh
 ~# sh get-docker.sh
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
      
