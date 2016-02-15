## Wwidd instalation tutorial for `Ubuntu 7.04`

##### 1. First install the dependencies:
```
sudo apt-get install vlc ffmpeg sqlite3 git-core curl build-essential libssl-dev libblkid-dev libvolume-id-dev uuid-dev python-json
```

##### 2. Install flock (part of util-linux-ng) from source
```
mkdir -p ~/util-linux-ng/
cd ~/util-linux-ng/
wget -q https://www.kernel.org/pub/linux/utils/util-linux/v2.13/util-linux-ng-2.13.tar.gz --no-check-certificate
tar -zxvf util-linux-ng-2.13.tar.gz
cd ~/util-linux-ng/util-linux-ng-2.13
./configure
make
sudo cp ~/util-linux-ng/util-linux-ng-2.13/sys-utils/flock /usr/bin/
```
- if everything went right, remove the util-linux-ng sources:
```
rm -rf ~/util-linux-ng/
```

##### 3. install the nvm (Node Version Module):
```
git clone git://github.com/creationix/nvm.git ~/.nvm && cd ~/.nvm && git checkout `git describe --abbrev=0 --tags`
source $NVM_DIR/nvm.sh 2>/dev/null
echo 'export NVM_DIR="$HOME/.nvm"' >> $HOME/.bashrc
echo '[ -s "$NVM_DIR/nvm.sh" ] && . "$NVM_DIR/nvm.sh"' >> $HOME/.bashrc
sed -i '1 i\#!/bin/bash' nvm.sh
sed -i 's/curl -q -w/curl -q --insecure -w/g' nvm.sh
sed -i 's/sh --server-response/sh --no-check-certificate --server-response/g' nvm.sh
sed -i 's/curl -q \$/curl -q --insecure \$/g' nvm.sh
sed -i 's/ eval wget \$/ eval wget --no-check-certificate \$/g' nvm.sh
```

##### 4. Install the nodejs v0.9.0 on nvm:
```
nvm install -s v0.9.0
```