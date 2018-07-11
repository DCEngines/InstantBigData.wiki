# How to Access InstantBigData via VPN

## Linux
To connect to VPN on Linux client computer, please follow these steps:
* **Installing an OpenVPN client**:

  Usually, the easiest way to install an OpenVPN client is to use the package management system for your particular Linux distribution.  Run one of the following commands (as `root`):

  **Fedora/CentOS/RedHat**:

    > yum install openvpn


    ##### NOTE: OpenVPN Access Server is not compatible with any version below the 2.1 OpenVPN Community/Linux client!

  **Ubuntu/Debian**:

    > apt-get install openvpn

  Once the openvpn package is fetched from the Internet and installed, run the client with the --version argument to make sure that it is working:
  > openvpn --version

* **Run the OpenVPN client**:

  Usually, the easiest way to install an OpenVPN client is go to folder where client file is and use the --config argument to specify the client config file.
  > openvpn --config client-config-file.ovpn

  It will prompt for VPN user Credential. After inputting the credential, one is now connected to remote VPN server.

Above steps are taken from this [link](https://openvpn.net/index.php/access-server/docs/admin-guides/182-how-to-connect-to-access-server-with-linux-clients.html).

## MAC

A popular OpenVPN client for MacOSX is [Tunnelblick](https://tunnelblick.net/). It can be obtained for free from https://tunnelblick.net. Follow these basic steps to use Tunnelblick:
* Download the Tunnelblick disk image file (a ".dmg" file) from https://tunnelblick.net.
* Open the downloaded disk image file (which mounts the disk image).
* Double-click the Tunnelblick icon (it may be labeled "Tunnelblick.app") and you will be guided through the installation of the program.
* Once you have installed Tunnelblick. you can now launch Tunnelblick and add the VPN client configure file.Then it will ask for vpn user credential.
* Tunnelblick will install and secure the configuration. If left running when you log out or shut down your computer, Tunnelblick will be launched automatically when you next log in or start your computer.

The first time Tunnelblick is run on a given Mac, it will ask the user for a system administrator's username and password. This is necessary because Tunnelblick must have root privileges to run, as it modifies network settings as part of connecting to the VPN.

Above steps are taken from this [link](https://openvpn.net/index.php/access-server/docs/admin-guides-sp-859543150/howto-connect-client-configuration/183-how-to-connect-to-access-server-from-a-mac.html).

## Windows
To connect to VPN on Windows 10 client computer, please follow these steps:
* Download and install [OpenVPN installer](https://openvpn.net/index.php/open-source/downloads.html).
* Double click OpenVPN software to install program.
* Copy connecting config file(.ovpn file) to the OpenVPN folder. Open "C:\Program Files\OpenVPN\config" folder (the path is depending on where the OpenVPN software installed on) and copy the .ovpn file here.
* Connect VPN Server
  * Right click the _OpenVPN icon_ on the desktop and click _Run as administrator_.
  * OpenVPN GUI will show up on the windows task list. Right click the icon and click _Connect_.
  * Enter Username and Password for authentication.
  * You can see the below screen if connecting successfully.

Above steps are taken from this [link](https://www.asus.com/in/support/FAQ/1004469/).
