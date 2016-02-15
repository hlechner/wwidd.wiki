## Wwidd instalation tutorial for `Ubuntu 7.04`

##### 1. First install the dependencies:
```
sudo apt-get install vlc ffmpeg sqlite3 git-core curl build-essential libssl-dev
```

##### 2. Install flock (part of util-linux-ng) from source
```
mkdir -p "~/util-linux-ng/"
wget -q https://www.kernel.org/pub/linux/utils/util-linux/v2.13/util-linux-ng-2.13.tar.gz --no-check-certificate -O "~/util-linux-ng/"
tar -zxvf util-linux-ng-2.13.tar.gz
cd "~/util-linux-ng/util-linux-ng-2.13"
./configure
make
sudo cp "~/util-linux-ng/util-linux-ng-2.13/sys-utils/" /usr/bin/
```
- if everything went right, remove the util-linux-ng sources:
```
rm -rf "~/util-linux-ng/"
```

##### 3. install the nvm (Node Version Module):
```
curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.30.2/install.sh --insecure | bash
```