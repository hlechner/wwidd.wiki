### Default
```
* curl
* bsdtar

* xterm
* sha256sum (freebsd: sha256)
* ifconfig
+ bash

* wget
* nc
* md5sum (freebsd: md5)
+ mktemp
+ unzip

* zenity
+ readlink
+ dirname
+ printf
```

---

```bash
commands_test=("curl" "bsdtar" "xterm" "sha256sum" "ifconfig" "bash" "wget" "nc" "md5sum" "mktemp" "unzip" "zenity" "readlink" "dirname" "printf")

for index in ${!commands_test[*]};do printf "${commands_test[$index]}"": ";if ( ! hash "${commands_test[$index]}" 2>/dev/null );then printf "\e[1;31mNO\e[0m";else printf "\e[1;34mYES\e[0m";fi;printf "\n";done
```
---

### Ubuntu 4.10:
```javascript
curl: NO
bsdtar: NO
xterm: YES
sha256sum: NO
ifconfig: YES
bash: YES
wget: YES
nc: YES
md5sum: YES
mktemp: YES
unzip: YES
zenity: YES
readlink: YES
dirname: YES
printf: YES
```

### Ubuntu 7.04:
```javascript
curl: NO
bsdtar: NO
xterm: YES
sha256sum: YES
ifconfig: YES
bash: YES
wget: YES
nc: YES
md5sum: YES
mktemp: YES
unzip: YES
zenity: YES
readlink: YES
dirname: YES
printf: YES
```

### Ubuntu 10.04:
```javascript
curl: NO
bsdtar: NO
xterm: YES
sha256sum: YES
ifconfig: YES
bash: YES
wget: YES
nc: YES
md5sum: YES
mktemp: YES
unzip: YES
zenity: YES
readlink: YES
dirname: YES
printf: YES

```

### Ubuntu 15.10:
```javascript
curl: YES
bsdtar: NO
xterm: YES
sha256sum: YES
ifconfig: YES
bash: YES
wget: YES
nc: YES
md5sum: YES
mktemp: YES
unzip: YES
zenity: YES
readlink: YES
dirname: YES
printf: YES
```

### Kubuntu 15.10:
```javascript
curl: NO
bsdtar: NO
xterm: NO
sha256sum: YES
ifconfig: YES
bash: YES
wget: YES
nc: YES
md5sum: YES
mktemp: YES
unzip: YES
zenity: NO
readlink: YES
dirname: YES
printf: YES
```


### Debian 8.3.0
```javascript
curl: NO
bsdtar: NO
xterm: YES
sha256sum: YES
ifconfig: NO
bash: YES
wget: YES
nc: YES
md5sum: YES
mktemp: YES
unzip: YES
zenity: YES
readlink: YES
dirname: YES
printf: YES
```

### Manjaro 15.12:
```javascript
curl: YES
bsdtar: YES
xterm: NO
sha256sum: YES
ifconfig: YES
bash: YES
wget: YES
nc: NO
md5sum: YES
mktemp: YES
unzip: YES
zenity: YES
readlink: YES
dirname: YES
printf: YES
```

### Fedora 23:
```javascript
curl: YES
bsdtar: NO
xterm: NO
sha256sum: YES
ifconfig: YES
bash: YES
wget: YES
nc: YES
md5sum: YES 
mktemp: YES
unzip: YES
zenity: YES
readlink: YES
dirname: YES
printf: YES
```

### Mint 17.3:
```javascript
curl: NO
bsdtar: NO
xterm: NO
sha256sum: YES
ifconfig: YES
bash: YES
wget: YES
nc: YES
md5sum: YES
mktemp: YES
unzip: YES
zenity: YES
readlink: YES
dirname: YES
printf: YES
```

### Sabayon 16.02:
```javascript
curl: YES
bsdtar: YES
xterm: YES
sha256sum: YES
ifconfig: YES
bash: YES
wget: YES
nc: NO
md5sum: YES
mktemp: YES
unzip: YES
zenity: YES
readlink: YES
dirname: YES
printf: YES
```

### Kali:
```javascript
curl: YES
bsdtar: NO
xterm: YES
sha256sum: YES
ifconfig: YES
bash: YES
wget: YES
nc: YES
md5sum: YES
mktemp: YES
unzip: YES
zenity: YES
readlink: YES
dirname: YES
printf: YES
```

### CentOS 7-1511:
```javascript
curl: YES
bsdtar: NO
xterm: NO
sha256sum: YES
ifconfig: YES
bash: YES
wget: YES
nc: YES
md5sum: YES
mktemp: YES
unzip: YES
zenity: YES
readlink: YES
dirname: YES
printf: YES
```

### FreeBSD 10.2 (DVD ISO: gnome3 + guest-additions):
```javascript
curl: YES
bsdtar: YES
xterm: YES
sha256sum: NO
ifconfig: YES
bash: YES
wget: NO
nc: YES
md5sum: NO
mktemp: YES
unzip: YES
zenity: YES
readlink: YES
dirname: YES
printf: YES
```