This information describes how to install OpenSwitch OPX Base on Dell EMC S6000-ON/S6010-ON, S4048-ON/S4048T, and Z9100-ON platforms.

## Requirements
- Dell ONIE-enabled device with ONIE pre-installed
- OPX ONIE installer binary
- OPX Base package
- (Optional) OPX enhancement package

## Before you start
Verify you have connected the ONIE-enabled device correctly:

**1**. Connect a serial cable/terminal emulator to the system Console port and set at 115200, 8 data bits, and no parity.

**2**. Connect the Management port to the network to install and/or download an OPX Base image.

> **NOTE**: The front panel ports that connect to the switching ASIC are not available in an ONIE installation.

See the _Getting Started Guide_ shipped with your specific device to locate the Console and Management ports.

## Install generic OPX Base image

When you power up the ONIE-enabled device, the boot menu displays with the software pre-loaded on your system:

* **Install OS** — Installs an OPX Base image offering both zero touch through DHCP or manual installation.
* **Rescue** — Provides access to troubleshoot or re-install an ONIE image.
* **Uninstall OS** — Deletes the contents of all disk partitions except ONIE.
* **Update ONIE** — Installs a new ONIE image.
* **Embed ONIE** — Formats an empty disk and installs ONIE.
* **Diag ONIE** — Runs system diagnostics.

> **NOTE**: If you have a current OS installed on your ONIE-enabled device, use the **Uninstall OS** option before starting installation of the OPX Base image.

### Automatic installation
You can automatically (zero-touch) install an OPX Base image using the ONIE discovery process (see [Software image discovery](https://github.com/opencomputeproject/onie/wiki/Design-Spec-SW-Image-Discovery)). Before you start installation, ensure that the image file follows the naming convention required for ONIE auto-discovery. The image filename must start with the keyword "onie-installer".

### Manual installation
If the DHCP server not available, there are a number of other ways to install the OPX Base image. This information describes how to install an OPX Base image over a network. 

To start installation, you need the IP address of the Management interface, along with the IP address and path of the ONIE image. If an IP address for the Management interface is not found when the switch boots, 192.168.3.10 is automatically assigned by default.

**1.** Store the OPX Base image on an HTTP/TFTP/FTP server.

**2.** Power up the switch and boot ONIE.

**3.** Select `ONIE: Install` for automatic-discovery or `ONIE: Uninstall OS` for manual installation.

**4.** (Optional) Stop the ONIE discovery process if using manual installation.  

    $ onie-discovery-stop
          
**5.** (Optional) Configure the Management port IP address.  

    $ ifconfig eth0 <ipaddress> netmask <mask>

**6.** (Optional) Configure the default gateway.

    $ route add default gw <gateway-IP>

**7.** (Optional) Install the OPX Base image on the switch.  

    $ onie-nos-install http://dell-networking.bintray.com/opx-images/opx-onie-installer_1.1_amd64.bin

> **NOTE**: If you are using a hostname instead of an IP address, don't forget to add the DNS server. 
  
    $ echo "nameserver 8.8.8.8" > /etc/resolv.conf

The ONIE software automatically reboots the switch. You are now ready to install the OPX Base package.

## Install OPX Base package
**1**. Before installing the OPX Base package, configure the IP address for the Management port (if not configured).

    $ ifconfig eth0 <ipaddress> netmask <mask>

**2**. Configure the default gateway (if not configured).

    $ route add default gw <gateway-IP>
 
You can use two methods to install the OPX Base packages:

* Transfer all packages to the local device file system, and install them using regular Linux tools (`dpkg`, `apt-get`), OR
* Install from an external/remote OPX Base package repository.

### OPX Base repository
**1.** Configure _/etc/apt/sources.list_ to point to the external OPX Base package repository.

    $ deb http://dl.bintray.com/open-switch/opx-apt jessie main
    $ deb https://dell-networking.bintray.com/opx-apt jessie main

**2.** Update and install the package.

    $ sudo apt-get update
    $ sudo apt-get install opx-dell-s6000
    $ reboot

**3.** Log into the switch with **admin** as the default username and password. See [Operations and commands](https://github.com/open-switch/opx-docs/wiki/OPX-Base-operations-and-commands) for more information.

## Install OPX enhancement package
You can optionally install an OPX enhancement package binary which allows you to get Dell EMC support for your ON-Series switch. Purchase of the OPX enhancement package allows you to download software images posted within the first 90 days of ownership. To extend the software entitlement, you must have a Dell EMC ProSupport or ProSupport Plus contract on your hardware.

**1**. Sign into the Dell digital locker ([DDL](https://www.dell.com/support/software/us/en/19/)) using your account credentials.

**2**. Locate the hardware product name with the entitlement ID and order number.

**3**. Check that the service tag of the purchased device displays in the _Assigned to:_ field on the Products page.

**4**. Click **Available for Download**.

**5**. Select how you would like to receive the license key — by email or downloaded locally.

**6**. Click **Submit**.

**7**. Save the `license.zip` file locally or to a remote workstation.

**8**. Open the zip file and locate the license file in the Dell folder.

### Install license file

**1**. Log into OPX Base (see [OPX Base operations and commands](https://github.com/open-switch/opx-docs/wiki/OPX-Base-operations-and-commands)).

**2**. Install the license file in EXEC mode.

    license install {ftp: | http: | localfs: | scp: | sftp: | tftp: | usb: | filepath/filename}

See the [licence FAQ](https://www.dell.com/support/software/us/en/19/DEFAULT/QUICKSTARTGUIDE) or [My Account](http://www.dell.com/support/contents/us/en/19/ARTICLE/ESUPPORT-ORDER-SUPPORT/MY-ACCOUNT) for more information about DDL.