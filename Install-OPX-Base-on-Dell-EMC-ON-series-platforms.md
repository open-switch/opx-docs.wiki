This information describes how to install OpenSwitch OPX Base on Dell EMC Networking S3048-ON, S4048-ON/S4048T, S4128F-ON/S4128T-ON, S4148F-ON/S4148FE-ON, S4148T-ON, S6010-ON, and Z9100-ON platforms.

> **NOTE**: The S6000-ON has reached end of life by Dell EMC Networking.

## Requirements
- Dell ONIE-enabled device with ONIE pre-installed
- OPX ONIE installer binary
- OPX Base package

> **NOTE**: Upgrading to OpenSwitch OPX 2.2.0 must be done via ONIE. Future releases may support the `apt-get upgrade` command.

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

**4.** Stop the ONIE discovery process if using manual installation.  

    $ onie-discovery-stop
          
**5.** Configure the Management port IP address.  

    $ ifconfig eth0 <ipaddress> netmask <mask>

**6.** (Optional) Configure the default gateway.

    $ route add default gw <gateway-IP>

**7.** Install the OPX Base image on the switch.  

    $ onie-nos-install http://archive.openswitch.net/installers/2.2.0-dev/Dell-EMC/PKGS_OPX-2.2.0-dev2-installer-x86_64.bin

> **NOTE**: If you are using a hostname instead of an IP address, don't forget to add the DNS server. 
  
    $ echo "nameserver 8.8.8.8" > /etc/resolv.conf

The ONIE software automatically reboots the switch. You are now ready to install the OPX Base package.

### OPX Base repository

**1.** Add the OPX package repositories

```bash
curl -fsSL https://bintray.com/user/downloadSubjectPublicKey?username=dell-networking | sudo apt-key add -                                                                                                  
curl -fsSL https://bintray.com/user/downloadSubjectPublicKey?username=open-switch | sudo apt-key add -
echo "deb http://dell-networking.bintray.com/opx-apt jessie main" | sudo tee -a /etc/apt/sources.list
echo "deb http://dl.bintray.com/open-switch/opx-apt jessie main" | sudo tee -a /etc/apt/sources.list
sudo apt-get update
```

**2.** (Optional) Upgrade the pre-installed OPX Base package.

```bash
sudo apt-get upgrade
sudo reboot
```

**3.** Log into the switch with `admin` as the default username and password. See [Operations and commands](https://github.com/open-switch/opx-docs/wiki/OPX-Base-operations-and-commands) for more information.