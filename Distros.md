Distro Tested:

- **Ubuntu 4.10**: `warty-release-install-amd64.iso`
- **Ubuntu 7.04**: `ubuntu-7.04-desktop-amd64.iso`
- **Ubuntu 10.04**: `ubuntu-10.04-desktop-amd64.iso`
- ![image](https://cloud.githubusercontent.com/assets/11244067/12970726/981b6538-d079-11e5-838a-edf582fbc365.png) **Ubuntu 15.10**: `ubuntu-15.10-desktop-amd64.iso`
- ![image](https://cloud.githubusercontent.com/assets/11244067/12970697/4076ba94-d079-11e5-9780-70dafd07c25b.png) **Kubuntu 15.10**: `kubuntu-15.10-desktop-amd64.iso`
- ![image](https://cloud.githubusercontent.com/assets/11244067/12970605/07555d02-d078-11e5-8053-a6c2bf3264ea.png) **Debian 8.3.0**: `debian-8.3.0-amd64-netinst.iso` -- **details**: installed `gnome3`
- **Manjaro 15.12**: `manjaro-gnome-15.12-x86_64.iso`
- ![image](https://cloud.githubusercontent.com/assets/11244067/12970665/de427548-d078-11e5-9b6d-1d8a26247807.png) **Fedora 23**: `Fedora-Live-Workstation-x86_64-23-10.iso` -- **details**: installed `gnome3`
- **Mint 17.3**: `linuxmint-17.3-cinnamon-64bit.iso`
- **Sabayon 16.02**: `Sabayon_Linux_16.02_amd64_GNOME.iso`
- **Kali**: `kali-linux-2016.1-amd64.iso`
- **CentOS 7-1511**: `CentOS-7-x86_64-DVD-1511.iso` -- **details**: installed `gnome3`
- ![image](https://cloud.githubusercontent.com/assets/11244067/12970583/ab611e78-d077-11e5-957f-8858c595fbe3.png) **FreeBSD 10.2**: `FreeBSD-10.2-RELEASE-amd64-dvd1.iso` -- **details**: installed `gnome3`,`xorg`,`gdm` through `pkg`

---

Command | - | Installed | Not Installed
-----|-----|------|-----
**curl** | | `Ubuntu 15.10` `Manjaro 15.12` `Fedora 23` `Sabayon 16.02` `Kali` `CentOS 7-1511` `FreeBSD 10.2` | `Ubuntu 4.10` `Ubuntu 7.04` `Ubuntu 10.04` `Kubuntu 15.10` `Debian 8.3.0` `Mint 17.3`
**bsdtar** | | `Manjaro 15.12` `Sabayon 16.02` `FreeBSD 10.2` | `Ubuntu 4.10` `Ubuntu 7.04` `Ubuntu 10.04` `Ubuntu 15.10` `Kubuntu 15.10` `Debian 8.3.0` `Fedora 23` `Mint 17.3` `Kali` `CentOS 7-1511`
**xterm** | | `Ubuntu 4.10` `Ubuntu 7.04` `Ubuntu 10.04` `Ubuntu 15.10` `Debian 8.3.0` `Sabayon 16.02` `Kali` `FreeBSD 10.2` | `Kubuntu 15.10` `Manjaro 15.12` `Fedora 23` `Mint 17.3` `CentOS 7-1511`
**sha256sum** | | `Ubuntu 7.04` `Ubuntu 10.04` `Ubuntu 15.10` `Kubuntu 15.10` `Debian 8.3.0` `Manjaro 15.12` `Fedora 23` `Mint 17.3` `Sabayon 16.02` `Kali` `CentOS 7-1511` | `Ubuntu 4.10` `FreeBSD 10.2`
**ifconfig** | | `Ubuntu 4.10` `Ubuntu 7.04` `Ubuntu 10.04` `Ubuntu 15.10` `Kubuntu 15.10` `Manjaro 15.12` `Fedora 23` `Mint 17.3` `Sabayon 16.02` `Kali` `CentOS 7-1511` `FreeBSD 10.2` | `Debian 8.3.0`
**bash** | :star: | `Ubuntu 4.10` `Ubuntu 7.04` `Ubuntu 10.04` `Ubuntu 15.10` `Kubuntu 15.10` `Debian 8.3.0` `Manjaro 15.12` `Fedora 23` `Mint 17.3` `Sabayon 16.02` `Kali` `CentOS 7-1511` `FreeBSD 10.2`
**wget** | | `Ubuntu 4.10` `Ubuntu 7.04` `Ubuntu 10.04` `Ubuntu 15.10` `Kubuntu 15.10` `Debian 8.3.0` `Manjaro 15.12` `Fedora 23` `Mint 17.3` `Sabayon 16.02` `Kali` `CentOS 7-1511` | `FreeBSD 10.2`
**nc** | | `Ubuntu 4.10` `Ubuntu 7.04` `Ubuntu 10.04` `Ubuntu 15.10` `Kubuntu 15.10` `Debian 8.3.0` `Fedora 23` `Mint 17.3` `Kali` `CentOS 7-1511` `FreeBSD 10.2` | `Manjaro 15.12` `Sabayon 16.02`
**md5sum** | | `Ubuntu 4.10` `Ubuntu 7.04` `Ubuntu 10.04` `Ubuntu 15.10` `Kubuntu 15.10` `Debian 8.3.0` `Manjaro 15.12` `Fedora 23` `Mint 17.3` `Sabayon 16.02` `Kali` `CentOS 7-1511` | `FreeBSD 10.2`
**mktemp** | :star: | `Ubuntu 4.10` `Ubuntu 7.04` `Ubuntu 10.04` `Ubuntu 15.10` `Kubuntu 15.10` `Debian 8.3.0` `Manjaro 15.12` `Fedora 23` `Mint 17.3` `Sabayon 16.02` `Kali` `CentOS 7-1511` `FreeBSD 10.2`
**unzip** | :star: | `Ubuntu 4.10` `Ubuntu 7.04` `Ubuntu 10.04` `Ubuntu 15.10` `Kubuntu 15.10` `Debian 8.3.0` `Manjaro 15.12` `Fedora 23` `Mint 17.3` `Sabayon 16.02` `Kali` `CentOS 7-1511` `FreeBSD 10.2`
**zenity** | | `Ubuntu 4.10` `Ubuntu 7.04` `Ubuntu 10.04` `Ubuntu 15.10` `Debian 8.3.0` `Manjaro 15.12` `Fedora 23` `Mint 17.3` `Sabayon 16.02` `Kali` `CentOS 7-1511` `FreeBSD 10.2` | `Kubuntu 15.10` 
**readlink** | :star: | `Ubuntu 4.10` `Ubuntu 7.04` `Ubuntu 10.04` `Ubuntu 15.10` `Kubuntu 15.10` `Debian 8.3.0` `Manjaro 15.12` `Fedora 23` `Mint 17.3` `Sabayon 16.02` `Kali` `CentOS 7-1511` `FreeBSD 10.2`
**dirname** | :star: | `Ubuntu 4.10` `Ubuntu 7.04` `Ubuntu 10.04` `Ubuntu 15.10` `Kubuntu 15.10` `Debian 8.3.0` `Manjaro 15.12` `Fedora 23` `Mint 17.3` `Sabayon 16.02` `Kali` `CentOS 7-1511` `FreeBSD 10.2`
**printf** | :star: | `Ubuntu 4.10` `Ubuntu 7.04` `Ubuntu 10.04` `Ubuntu 15.10` `Kubuntu 15.10` `Debian 8.3.0` `Manjaro 15.12` `Fedora 23` `Mint 17.3` `Sabayon 16.02` `Kali` `CentOS 7-1511` `FreeBSD 10.2`

Details:
- **FreeBSD** has the commands: *md5*, *sha256* instead of *md5sum*, *sha256sum*

---

Commands:
```bash
commands_test=("curl" "bsdtar" "xterm" "sha256sum" "ifconfig" "bash" "wget" "nc" "md5sum" "mktemp" "unzip" "zenity" "readlink" "dirname" "printf")

for index in ${!commands_test[*]};do printf "${commands_test[$index]}"": ";if ( ! hash "${commands_test[$index]}" 2>/dev/null );then printf "\e[1;31mNO\e[0m";else printf "\e[1;34mYES\e[0m";fi;printf "\n";done
```