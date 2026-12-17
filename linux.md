# Linux

## Files

[Unix Files](unix.md#files)

## Variables

[Unix Variables](unix.md#variables)

```
# RedHat: /etc/pki/tls/certs/ca-bundle.crt
# or /etc/ssl/certs/ca-bundle.crt
SSL_CERT_FILE="/etc/ssl/certs/ca-certificates.crt"
CURL_CA_BUNDLE="/etc/ssl/certs/ca-certificates.crt"
AWS_CA_BUNDLE="/etc/ssl/certs/ca-certificates.crt"
REQUESTS_CA_BUNDLE="/etc/ssl/certs/ca-certificates.crt"
NODE_EXTRA_CA_CERTS="/etc/ssl/certs/ca-certificates.crt"
```

## file
```
file </path/to/file>
```

## stat
```
stat </path/to/file>
```

## ln
```
# symlink (soft link)
ln -s <destination/target-dir/file> <link-name>
```

## find
```
# find and ignore permission denied errors
find / -name "filename*" 2>/dev/null
# recursively find all files in cwd and call dos2unix for them
find . -type f -print0 | xargs -0 dos2unix
# recursively find all files in cwd containing the given regular expression
find . -type f -print0 | xargs -0 grep <regex>
```

## sed
```
grep -rl [-I] <old-string> . [--exclude-dir=.git] | xargs sed -i 's/<old-string>/<new-string>/g'
```

## chroot
```
# 1. single command (specific process and child processes)
chroot <new-root> [<command <arg>>]
# 2. shell invocation
chroot /mnt/new-root /bin/bash [-c "apt update && apt install -y curl"]
# 3. open interactive shell
chroot /mnt/new-root
```

## useradd
```
# useradd = low-level, predictable, scriptable, widely available
# adduser = interactive wrapper for useradd
# use `passwd <username>` instead of -p
# -U = create group with the same name as the user, and add user to this group
# -g = primary user gid
# -G = list of supplementary groups which the user is also member of
useradd -m|--create-home [-s|--shell /bin/bash] -u|--uid <numerical-uid(1000,1001)> -U|--user-group -d|--home-dir /home/<username> -g|--gid <primary-user-gid> -G|--groups adm,dialout,cdrom,floppy,sudo,audio,dip,video,plugdev,netdev [-p|--password $(echo "<password>" | openssl passwd -1 -stdin)] <username>
```

## groupadd
```
# addgroup = interactive wrapper for groupadd
groupadd -g|--gid <gid> <group-name>
groupdel <group-name>
```

## groupadd + useradd
```
export USERNAME=<username>
export USER_HOME=/home/<username>
export GROUPNAME=<username>

export UID=1000
export GID=1000
export LANG="C.UTF-8"
export LC_ALL="C.UTF-8"

groupadd -g $GID $GROUPNAME && \
    useradd -u $UID -g $GID $USERNAME && \
    mkdir -p $USER_HOME && \
    chown -R $UID:$GID $USER_HOME && \
    chmod -R u+rwx ${USER_HOME} && \
    grep ${USERNAME} /etc/passwd
```

## usermod
```
# add user (a) to group (G)
sudo usermod -aG <group-name(sudo)> <username>
# unlock (-U) root
usermod -U root
```

## passwd

- /etc/passwd
- /etc/shadow

```
# set password for <username>
passwd <username>
# unlock root if password is set
sudo passwd -u root
# set password for root
sudo passwd root
# get account status (P = usable password, L = locked, NP = no password)
sudo passwd -S root
# try to become root
su -

# manually add user in /etc/passwd
# UID 0 is root, use 1001
# GID 0 is root group, use 1001
echo "<username>:x:<uid>:<gid>::/home/<username>:/sbin/nologin" >>/etc/passwd
sudo grep '^root:' /etc/shadow

# if `whoami` fails to resolve the UID to a user, add the UID retrieved with `id -u` in /etc/passwd
if ! whoami &>/dev/null; then
    echo "default:x:$(id -u):0::${HOME}:/sbin/nologin" >>/etc/passwd
fi
```

### /etc/passwd
```
root:x:0:0:root:/root:/bin/bash
<username>:x:1001:1002::/home/<username>:/bin/bash
```

### /etc/shadow
```
# * = no password, ! = locked
root:*:19836:0:99999:7:::
<username>:$<hashed-password>:20427:0:99999:7:::
```

## chpasswd
```
echo '<username>:<password>' | sudo chpasswd
```

## id
```
command -v id # /usr/bin/id
id -u # 1001 (0=root)
id -un # <username>
```

## sudo

- /etc/sudoers
- /etc/sudoers.d/

```
# adapt timestamp timeout
# Defaults        env_reset, timestamp_timeout=30
# 30 = 30 min, 0 = every time, -1 = unlimited for session
sudo visudo
# list, check if user is allowed to run sudo
sudo -l [-U <username>]
# validate own password
sudo -v
sudo -nv 2>/dev/null && echo "Session active" || echo "Password required"
sudo sudo -V | grep "Path to authentication timestamp dir"
sudo ls -l /run/sudo/ts
groups [<username>] | grep "sudo"
# delete timestamp
sudo -k
# become root via sudo
sudo su -
# sudoers
## use `visudo` for explanation of user priviledge definition
### user can execute on all hosts without a password all commands
### `<username> ALL=(<user>:<group>) NOPASSWD` allows sudo with any user (sudo -u <username>) and any group (sudo -g <group>)
echo "<username> ALL=(ALL:ALL) NOPASSWD: ALL" >>/etc/sudoers
## or
echo "<username> ALL=(ALL:ALL) NOPASSWD: ALL" >>/etc/sudoers.d/10-users

### `<username> ALL = NOPASSWD` allows root only (sudo -u root)
echo "<username> ALL = NOPASSWD: ALL" >>/etc/sudoers
echo "<username> ALL = NOPASSWD: ALL" >>/etc/sudoers.d/10-users
```

## chown
```
chown [-R] <owner-uid>:<group-gid> <file>
chown -R $UID:$GID /home/<username>
chown root:root /usr/bin/<filename> /usr/lib/<filename>
```

## chmod
```
chmod [-R] <mode> <file>
chmod -R u+rwx(=<s>7<go>) /home/<username>

# write permissions for user, group and others for /etc/passwd
# use `chgrp 0 /etc/passwd` and `chmod g=u /etc/passwd` instead
chmod ugo+w /etc/passwd

# write and execute permissions for user, group and others for /etc
chmod ugo+wx /etc

chmod -R [0]755 /usr/bin/<filename> /usr/lib/<filename>
```

## chgrp
```
# change group ownership to group with GID 0 (root group)
chgrp 0 /etc/passwd
# chgrp 0 /etc # for sed -i /etc/passwd
# copy user bits to group bits (644->664 or 700->770)
chmod g=u /etc/passwd
# chmod g=u /etc # for sed -i /etc/passwd
```

## readlink
```
# /bin/<program-name> -> /usr/bin/<program-name>
readlink -f $(which <program-name>)|<file-name>
```

## SysV

```
ls -lah /etc/init.d/
ls -lah /etc/rc*
// update-rc.d
update-rc.d <service> disable
update-rc.d apache2 disable
// or via chkconfig
sudo apt-get install chkconfig
chkconfig <service> off|on
chkconfig --add <service>
// or via sysv-rc-conf
sudo apt-get install sysv-rc-conf
// or via rcconf
sudo apt-get install rcconf
```

## systemd

### status, start and stop
```
systemctl status <service>
systemctl start <service>
systemctl stop <service>
```

### restart
```
systemctl restart docker
```

### daemon-reload (drop-in)
```
# add
mkdir -pv /etc/systemd/system/docker.service.d
echo -e "[Service]\nExecStart=\nExecStart=/usr/bin/dockerd -H fd:// --max-concurrent-uploads=1 --mtu=1000" | sudo tee /etc/systemd/system/docker.service.d/override.conf
systemctl daemon-reload
systemctl restart docker
# disable
mv -v /etc/systemd/system/docker.service.d/override.conf /etc/systemd/system/docker.service.d/override.conf.bkp
# remove
rm -v /etc/systemd/system/docker.service.d/http-proxy.conf
rm -v /etc/systemd/system/docker.service.d/override.conf
```

### list-unit-files
```
systemctl [--user] list-unit-files --type=service --state=enabled,running,generated
systemctl list-unit-files | grep -i enabled
systemctl list-unit-files | grep -i running
systemctl --user list-unit-files --type=service | grep -i tmux
```

### list-units
```
# systemd services in `state=active` and `sub=running`
systemctl [--user] list-units --type=service --state=running
# systemd services in `state=active` and `sub` either `running` or `exited`
systemctl list-units --type=service --state=active
##
systemctl --user list-units --type=service --state=active 2>/dev/null | grep -i tmux
```

### enable and disable
```
systemctl enable <service>
systemctl disable <service>
# remove /home/<user>/.config/systemd/user/default.target.wants/tmux.service
systemctl --user disable tmux.service
```

### show
```
systemctl show -p FragmentPath docker
systemctl show --property=Environment docker
```

### cat
```
systemctl cat docker
systemctl --user cat tmux.service
```

## ip
```
ip addr show eth0 | grep mtu
# 2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP group default qlen 1000
sudo ip link set dev eth0 mtu <new-max-transmission-unit-in-bytes (e.g. 1400)>
```

## netcat

Check network connectivity
```
nc -zv <host> <port>
```

Start network listening
```
nc -lk <port>
```

## nslookup
```
nslookup <name|address>
```

## dig
```
dig <name>
# reverse lookup
dig -x <address> [+short]

# SOA resolution of hostname returns CNAME or A record if zone (subdomain) of hostname and zone of returned record are different
dig [@<dns-server-ip>] SOA <hostname>
# SOA resolution of subdomain returns main (primary) DNS server
dig [@<dns-server-ip>] SOA <subdomain>

# NS resolution of hostname returns main (primary) DNS server of CNAME or A record
dig [@<dns-server-ip>] NS <hostname>

# NS resolution of subdomain returns authorative DNS servers
dig [@<dns-server-ip>] NS <subdomain>
```

## tar
```
mkdir -pv /tmp/subdir
# -xzvf for .tar.gz (.tgz)
tar -C|--directory= /tmp/subdir -xzvf /tmp/filename.<tar.gz|tgz>
# --zstd -xvf for .tar.zst
tar -C|--directory= /tmp/subdir --zstd -xvf /tmp/filename.tar.zst
# -xvf for .tar.gz (.tgz) and .tar.zst
tar -C|--directory= /tmp/subdir -xvf /tmp/filename.<tar.gz|tgz|tar.zst>
rm -v /tmp/filename.<tar.gz|tgz|tar.zst>
ls -lah /tmp/subdir
```

## ldapsearch
```
echo "TLS_REQCERT never" >>/etc/(open)ldap/ldap.conf
ldapsearch -x -H ldaps://<ldap-host>:636 -D "CN=TU001,OU=Service_Accounts,OU=Accounts,DC=domain,DC=rootdom,DC=net(user-cn)" -w '<password>(user-password)' -b "DC=rootdom,DC=net(search-base)" "cn=<user-id>(filter)" ["dn(request)"] [-d1]
```

## getent
```
getent hosts <hostname>
getent group <gid|groupname>
```

## apt

```
## apt files
/etc/apt/sources.list
/etc/apt/sources.list.d/azure-cli.list
/etc/apt/sources.list.d/docker.list
/etc/apt/sources.list.d/google-chrome.list
/etc/apt/sources.list.d/vscode.list
/etc/apt/sources.list.d/kubernetes.list
### deb822 files
/etc/apt/sources.list.d/ubuntu.sources
/etc/apt/sources.list.d/vscode.sources

## apt list
apt list --upgradable
apt list --installed [-qq|--quiet] <(*)package-name(*)>
apt list --installed gcc*
apt list --installed make*
apt list --installed "cmake*"
apt list --installed "*openjdk*"
apt list --installed "*pip*"
apt list --installed "code*"
apt list --installed "*chrome*"
apt list --installed "zstd"
apt list --installed "opencode*"

## apt update
### updates package cache
apt-get update # to fix 404 for install

## apt upgrade
apt-get [-s|--simulate] upgrade
apt-get [-u|--show-upgraded] [-V|--verbose-versions] [[--assume-no]] upgrade # show upgraded version summary
### apt list --installed [-qq|--quiet] <(*)package-name(*)>

## apt-cache search
apt-cache search <package-name>

## apt-cache policy
apt-cache policy <package-name>

## apt install
## apt install = interactive
## apt-get install = non-interactive
apt-get [-f|--fix-broken] [-m|--fix-missing] [[--no-cache]] install [-y] [--no-install-recommends] <package-name>|./<file-name>.deb

# /etc/apt/trusted.gpg.d/
ls -lah /etc/apt/trusted.gpg.d/
curl -sL https://packages.microsoft.com/keys/microsoft.asc | gpg --dearmor | sudo tee /etc/apt/trusted.gpg.d/microsoft.gpg >/dev/null

cat /etc/apt/sources.list.d/google-chrome.list
# deb [arch=amd64] https://dl.google.com/linux/chrome/deb/ stable main

cat /etc/apt/sources.list.d/vscode.list
# deb [arch=amd64,arm64,armhf] https://packages.microsoft.com/repos/code stable main

cat /etc/apt/sources.list.d/vscode.sources
# Types: deb
# URIs: https://packages.microsoft.com/repos/code
# Suites: stable
# Components: main
# Architectures: amd64
# Signed-By: /usr/share/keyrings/microsoft.gpg

## apt install gcc
echo "deb http://cz.archive.ubuntu.com/ubuntu mantic main" | sudo tee /etc/apt/sources.list.d/temporary-repository.list
sudo apt update
sudo apt install <package1> <packagen> # gcc-13 gcc-13-aarch64-linux-gnu
sudo rm /etc/apt/sources.list.d/temporary-repository.list
sudo apt update

## apt install python3-pip
sudo apt install python3-pip

## apt install cmake
sudo apt install cmake

## apt install (upgrade) google-chrome-stable
apt install google-chrome-stable

## apt install (upgrade) code (vscode)
apt install code

## apt install (upgrade) openjdk-21-jdk
apt install openjdk-21-jdk

## apt install (upgrade) zstd
apt install zstd

## apt install (upgrade) apache2-utils
apt install apache2-utils
command -v htpasswd

## apt install (upgrade) skopeo
apt install skopeo
command -v skopeo

## apt install azure-cli
echo "deb [arch=amd64] https://packages.microsoft.com/repos/azure-cli/ <repo-name>|noble main" | sudo tee /etc/apt/sources.list.d/azure-cli.list
sudo apt-get install azure-cli

## apt remove
apt-get remove <package-name>

## apt purge
apt purge <package1> <packagen>
```

## dpkg
```
## query
### -s (status)
dpkg -s <package> [... <package-n>]
### -S (search)
dpkg -S <file>
```

## pacman

Settings: `/etc/pacman.conf`.<br />
Packages are stored in `/var/cache/pacman/pkg/`.<br />

```
## query local packages (DB/repo)
pacman -Qs <string> [... <string-n>]
pacman -Qqe > pkglist.txt

## search remote DB/repo
pacman -Ss <string> [... <string-n>]

## display
### local
pacman -Qii <package>
### remote
pacman -Si <package>

## install (=sync remote DB/repo)
### -p (=print)
pacman -S [-p] --needed <package> [...<package-n>]
pacman -S --needed - < pkglist.txt
## reinstall
pacman -S <package>

## sysupgrade
### -S (Sync), -y (refresh), -u (sysupgrade), -p (print)
### never run pacman -Sy and avoid a refresh (-y) without an upgrade (-u)
pacman -Syu

## uninstall
### -R (Remove) -s (remove dependencies not required by other packages) -c (recursive) -n (prevent .pacsave file creation)
pacman -Rs <package>

## clean package cache
### delete cached versions of installed and uninstalled packages, except for the most recent three versions
paccache -r
### delete and retain <n> past versions
paccache -rk<n>

systemctl enable pacman-filesdb-refresh.timer
```

## yay
```
yay -Syu
```

## ca-certificates

- /etc/ssl/cert.pem<br />
Classic filename, file contains a list of CA certificates trusted for TLS server authentication usage, in the simple BEGIN/END CERTIFICATE file format, without distrust information. This file is a symbolic link that refers to the consolidated output created by the update-ca-trust command.

- /etc/ssl/certs/<br />
Classic directory, contains individual CA certificates trusted for TLS server authentication usage, in the simple BEGIN/END CERTIFICATE file format, without distrust information. Also includes the necessary hash symlinks expected by OpenSSL. The files are symbolic links that refer to the output created by the update-ca-trust command.

- /etc/ssl/certs/ca-bundle.crt<br />
Classic filename for compatibility with RHEL/Fedora, file contains a list of CA certificates trusted for TLS server authentication usage, in the simple BEGIN/END CERTIFICATE file format, without distrust information. This file is a symbolic link that refers to the consolidated output created by the update-ca-trust command.

- /etc/ssl/certs/ca-certificates.crt<br />
Classic filename for compatibility with Debian, file contains a list of CA certificates trusted for TLS server authentication usage, in the simple BEGIN/END CERTIFICATE file format, without distrust information. This file is a symbolic link that refers to the consolidated output created by the update-ca-trust command.

- /etc/ssl/certs/java/cacerts<br />
Classic filename, file contains a list of CA certificates trusted for TLS server authentication usage, in the Java keystore file format, without distrust information. This file is a symbolic link that refers to the consolidated output created by the update-ca-trust command.

## update-ca-certificates
```
# /usr/share/ca-certificates/ + /usr/sbin/update-ca-certificates
cp -v root_ca.crt /usr/share/ca-certificates/<sub-dir>/
sudo bash -c "if ! grep <sub-dir>/root_ca.crt /etc/ca-certificates.conf; then echo \"<sub-dir>/root_ca.crt\" >>/etc/ca-certificates.conf; fi;"
sudo update-ca-certificates # updates certificates in /etc/ssl/certs/ca-certificates.crt

# /usr/local/share/ca-certificates/ + /usr/sbin/update-ca-certificates
cp -v root_ca.crt /usr/local/share/ca-certificates/[sub-dir/]
sudo update-ca-certificates # updates certificates in /etc/ssl/certs/ca-certificates.crt
echo | openssl s_client -connect foo.whatever.com:443 -CApath /etc/ssl/certs
```

## update-ca-trust
```
ls -lah /etc/pki/tls/openssl.cnf
/etc/ssl/openssl.cnf -> /etc/pki/tls/openssl.cnf

ls -lah /etc/pki/ca-trust/extracted/pem/tls-ca-bundle.pem

/etc/ssl/cert.pem -> /etc/pki/ca-trust/extracted/pem/tls-ca-bundle.pem
/etc/ssl/certs/ca-bundle.crt -> /etc/pki/ca-trust/extracted/pem/tls-ca-bundle.pem
/etc/ssl/certs/ca-bundle.trust.crt -> /etc/pki/ca-trust/extracted/openssl/ca-bundle.trust.crt

/etc/pki/tls/cert.pem -> /etc/pki/ca-trust/extracted/pem/tls-ca-bundle.pem
/etc/pki/tls/certs/ca-bundle.crt -> /etc/pki/ca-trust/extracted/pem/tls-ca-bundle.pem

# /usr/bin/update-ca-trust
# ca-certificates package: /usr/share/pki/ca-trust-source/anchors/
cp -v *.crt /etc/pki/ca-trust/source/anchors/
update-ca-trust
```

## pwgen
```
pwgen -y|--symbols -s|--secure [<pw-length>|32] [<pw-count>|1] # generate one random password with a length of 32 characters including symbols
```

## base64
```
base64 [-w|--wrap 0] | -d
```

## pkill
```
pgrep -af </path/to/program>
# pgrep -af /usr/bin/code
# -0 (SIGNULL) -15 (SIGTERM) -9 (SIGKILL) -f (file)
pkill -0 -f </path/to/program> && echo "Process found and signal sent"
# pkill -0 -f /usr/bin/code && echo "Process found and signal sent"
pkill -15|-9 -f </path/to/program> && echo "Process found and signal sent"
# pkill -9 -f /usr/bin/code && echo "Process found and signal sent"
ps -ef | grep </path/to/programm> | grep -v grep
```

## update-alternatives
```
update-alternatives --config gcc
update-alternatives --install <link-src> <link-name> <link-target> <link-priority>
# link gcc to /etc/alternatives/gcc, which is a symlink to /usr/bin/gcc-10
update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-10 60
update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-13 70 --slave /usr/bin/g++ g++ /usr/bin/g++-13 --slave /usr/bin/gcov gcov /usr/bin/gcov-13
update-alternatives --remove gcc /usr/bin/gcc-13

update-java-alternatives --list
update-java-alternatives --set /path/to/java/version # /usr/lib/jvm/java-1.21.0-openjdk-amd64
```

## gcc
```
which gcc | xargs file
ls -lah /usr/bin/gcc*
# lrwxrwxrwx 1 root root  6 Jan 31  2024 /usr/bin/gcc -> gcc-13
# lrwxrwxrwx 1 root root 23 Dec 18 21:59 /usr/bin/gcc-13 -> x86_64-linux-gnu-gcc-13
# lrwxrwxrwx 1 root root  9 Jan 31  2024 /usr/bin/gcc-ar -> gcc-ar-13
# lrwxrwxrwx 1 root root 26 Dec 18 21:59 /usr/bin/gcc-ar-13 -> x86_64-linux-gnu-gcc-ar-13
# lrwxrwxrwx 1 root root  9 Jan 31  2024 /usr/bin/gcc-nm -> gcc-nm-13
# lrwxrwxrwx 1 root root 26 Dec 18 21:59 /usr/bin/gcc-nm-13 -> x86_64-linux-gnu-gcc-nm-13
# lrwxrwxrwx 1 root root 13 Jan 31  2024 /usr/bin/gcc-ranlib -> gcc-ranlib-13
# lrwxrwxrwx 1 root root 30 Dec 18 21:59 /usr/bin/gcc-ranlib-13 -> x86_64-linux-gnu-gcc-ranlib-13

ls -lah /usr/bin/x86_64-linux-gnu-gcc*
# lrwxrwxrwx 1 root root    23 Jan 31  2024 /usr/bin/x86_64-linux-gnu-gcc -> x86_64-linux-gnu-gcc-13
# -rwxr-xr-x 1 root root 1000K Dec 18 21:59 /usr/bin/x86_64-linux-gnu-gcc-13
# lrwxrwxrwx 1 root root    26 Jan 31  2024 /usr/bin/x86_64-linux-gnu-gcc-ar -> x86_64-linux-gnu-gcc-ar-13
# -rwxr-xr-x 1 root root   27K Dec 18 21:59 /usr/bin/x86_64-linux-gnu-gcc-ar-13
# lrwxrwxrwx 1 root root    26 Jan 31  2024 /usr/bin/x86_64-linux-gnu-gcc-nm -> x86_64-linux-gnu-gcc-nm-13
# -rwxr-xr-x 1 root root   27K Dec 18 21:59 /usr/bin/x86_64-linux-gnu-gcc-nm-13
# lrwxrwxrwx 1 root root    30 Jan 31  2024 /usr/bin/x86_64-linux-gnu-gcc-ranlib -> x86_64-linux-gnu-gcc-ranlib-13
# -rwxr-xr-x 1 root root   27K Dec 18 21:59 /usr/bin/x86_64-linux-gnu-gcc-ranlib-13

file /usr/bin/x86_64-linux-gnu-gcc-13
# /usr/bin/x86_64-linux-gnu-gcc-13: ELF 64-bit LSB executable, x86-64, version 1 (GNU/Linux), dynamically linked, interpreter /lib64/ld-linux-x86-64.so.2, BuildID[sha1]=9ac130c81c026cf6204ff71a70b526667a09122f, for GNU/Linux 3.2.0, stripped
```

## make
```
# file /usr/bin/make
which make | xargs file
# /usr/bin/make: ELF 64-bit LSB pie executable, x86-64, version 1 (SYSV), dynamically linked, interpreter /lib64/ld-linux-x86-64.so.2, BuildID[sha1]=dd791a7b726a553a077eb0dc5944da16b79ab723, for GNU/Linux 3.2.0, stripped
make --version
```

## time
```
# run the time binary with the explicit path and not the shell builtin in bash
# set time output format via TIME environment variable
export TIME="%E"
/usr/bin/time sleep 2 && echo "done"
```

## comm
```
# -1 suppress column 1 with lines unique to FILE1
# -2 suppress column 2 with lines unique to FILE2
# -3 suppress column 3 with lines that appear in both files
comm [-123]
# comm -13 returns lines only in the second file
myvars_before_source=$(compgen -A variable | grep '^myvar_' || true)
. myvars.sh
comm -13 <(echo "${myvars_before_source}" | sort) <(compgen -A variable | grep '^myvar_' | sort)
```

## Wayland
```
echo $XDG_SESSION_TYPE
echo $WAYLAND_DISPLAY
xlsclients # list applications running in a X11 session of the XServer of Xwayland
```

## Gnome
```
ps aux | grep gnome-keyring-daemon | grep -v grep
```

## KDE
```
ps aux | grep kwalletd | grep -v grep
```

## busctl
```
busctl --user tree org.freedesktop.secrets
```

## secret-tool

### secret-tool install
```
# Ubuntu
dpkg -s libsecret-1-0 gnome-keyring
sudo apt update && sudo apt install libsecret-1-0 gnome-keyring
sudo apt install libsecret-tools

# Arch
pacman -Qii libsecret gnome-keyring
pacman -S libsecret gnome-keyring

echo $DBUS_SESSION_BUS_ADDRESS
echo $XDG_CURRENT_DESKTOP
```

```
## lookup
secret-tool lookup name test
## store
secret-tool store --label="Test" drive main
```

## Seahorse

### Seahorse install
```
sudo pacman -S seahorse
```

## Docker
```
# add Docker gpg key
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
# add Docker repository
echo "deb [signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
# update repository
sudo apt update
# install Docker engine
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin [docker-compose]
# add user to docker group
sudo usermod -aG docker $USER
# check members of the docker group
grep docker /etc/group
# check installation
docker --version
# start docker service
sudo service docker start
# stop docker service
sudo service docker stop
```

## Skopeo
```
# xUbuntu_20.04 or xUbuntu_22.04
echo "deb http://download.opensuse.org/repositories/home:/alvistack/xUbuntu_20.04/ /" | sudo tee /etc/apt/sources.list.d/home:alvistack.list
curl -fsSL https://download.opensuse.org/repositories/home:alvistack/xUbuntu_20.04/Release.key | gpg --dearmor | sudo tee /etc/apt/trusted.gpg.d/home_alvistack.gpg > /dev/null

# xUbuntu_24.04
echo "deb http://download.opensuse.org/repositories/home:/alvistack/xUbuntu_24.04/ /" | sudo tee /etc/apt/sources.list.d/home:alvistack.list
curl -fsSL https://download.opensuse.org/repositories/home:alvistack/xUbuntu_24.04/Release.key | gpg --dearmor | sudo tee /etc/apt/trusted.gpg.d/home_alvistack.gpg > /dev/null

sudo apt update
sudo apt install skopeo
sudo apt install podman
skopeo --version
```

## sysctl

### fs.inotify
```
cat /proc/sys/fs/inotify/max_user_watches # returns 524288
echo fs.inotify.max_user_watches=524288 | sudo tee -a /etc/sysctl.conf && sudo sysctl -p
```
