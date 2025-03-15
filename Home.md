Welcome to the hori_control_systems wiki!

## Installation

You can either install this kernel module by manually building from source.

An openSUSE Tumbleweed package is also available:
[openSUSE Tumbleweed repositorie](https://download.opensuse.org/repositories/home:/BdMdesigN:/kernel/openSUSE_Tumbleweed/)

### Dependencies

Kernel modules require kernel headers to be installed. Use any
one of the right command for your distribution:

```shell
sudo apt install linux-headers-$(uname -r)   # Debian-based
sudo pacman -S linux-headers                 # Arch-based
sudo yum install kernel-devel kernel-headers # Fedora-based
```
For openSUSE Tumbleweed you get the latest kernel in the openSUSE Tumbleweed repositorie above

If none of the above work, please do open up an issue.

#### Manual installation
+ Unplug wheel and shifter from computer
+ Run
  ```shell
  git clone https://github.com/LinuxGamesTV/hori_control_systems.git
  cd hori_control_systems
  make
  sudo make install
  ```
+ Plug wheel and shifter back in
+ Reboot *(Optional, yet Recommended)*
