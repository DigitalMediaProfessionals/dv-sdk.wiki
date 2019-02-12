If the AI FPGA module is connected to the internet, one can update SDK or add new DMP packages from internet easily.

## Update SDK

The entire SDK is open source on GitHub. To update the SDK source, run the following commands:
```console
$ cd dv-sdk
$ git checkout master --recurse-submodules
$ git pull --recurse-submodules
```

## Update or Add new DMP packages

DMP has setup APT repository for packages provided by DMP. The updated driver, FPGA firmware and other new packages like kernel source can be installed using the Ubuntu APT utility. But first one needs to config the APT to use DMP APT repository.

Follow are the steps to config the APT to use DMP APT repository:

1. Create APT configuration file with login info:
    ```console
    $ sudo touch /etc/apt/auth.conf
    $ sudo chmod 0600 /etc/apt/auth.conf
    $ echo "machine zia-download.dmprof.com login <user> password <password>" | sudo tee -a /etc/apt/auth.conf
    ```
    One needs to use username and password obtained from DMP to fill the authentication info in the above command.
 
2. Add DMP APT repository to the source list:
    ```console
    $ echo "deb https://zia-download.dmprof.com/apt/ubu1804/ /" | sudo tee -a /etc/apt/sources.list.d/dmp.list
    ```
3. Update APT package list
    ```console
    $ sudo apt update
    ```

After the DMP APT repository is setup, One can then upgrade DMP provided packages just like other Ubuntu packages.  
For example, `sudo apt upgrade` will upgrade all installed packages to newest version, including DMP provided packages and Ubuntu packages. `sudo apt install <package name>` can then be used to install new packages provided by DMP.

## DMP provided packages:

| Package | Description |
|:------- |:----------- |
| zia-driver-c3 | Driver package for ZIA C3 AI FPGA module. |
| zia-driver-c2 | Driver package for ZIA C2 AI FPGA module. |
| zia-firmware-c3-emmc-100mhz | Firmware package for ZIA C3 AI FPGA module if booted from eMMC. |
| zia-firmware-c3-sd-100mhz | Firmware package for ZIA C3 AI FPGA module if booted from SD card. |
| zia-firmware-c2-sd-90mhz | Firmware package for ZIA C2 AI FPGA module. |
| zia-kernel-source-c3 | Kernel source package for ZIA C3 AI FPGA module. |
| zia-kernel-source-c2 | Kernel source package for ZIA C2 AI FPGA module. |

For example, `sudo apt install zia-kernel-source-c3` will install the kernel source under `/home/ubuntu/kernel/` on ZIA C3 AI FPGA module, which is required if one wants to build kernel drivers.