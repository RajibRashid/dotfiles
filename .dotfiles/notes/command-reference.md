# SysAdmin & Network Command Reference

## macOS

### System Defaults
```bash
# disable macos software update notification nag
#
defaults write com.apple.SoftwareUpdate MajorOSUserNotificationDate -date "2056-02-15 22:00:00 +0000"
defaults write com.apple.SoftwareUpdate UserNotificationDate -date "2056-02-15 22:00:00 +0000"

# add spacer to dock
#
defaults write com.apple.dock persistent-apps -array-add '{"tile-type"="spacer-tile";}'; killall Dock

# prevent creation of .ds_store files on network volumes
#
defaults write com.apple.desktopservices DONTWRITE-10NETWORKSTORES -bool TRUE
```

### Package Management (Homebrew)
```bash
# full maintenance sweep
#
brew update && brew upgrade && brew autoremove && brew cleanup

# granular maintenance steps
#
brew update
brew outdated; brew upgrade
brew autoremove
brew cleanup

# list installed packages (cli, gui casks, leaves, and dependency tree)
#
brew list --installed-on-request
brew list --cask
brew leaves
brew list -t

# uninstall package and clean up unused dependencies
#
brew uninstall <package-name>
```

---

## File System, Sync & ACLs

### Search, Cleanup & Permissions
```bash
# list extended attributes, acls, and flags
#
ls -lO@e

# strip all extended attributes recursively
#
find . -type f -print0 | xargs -0 xattr -c

# print filenames without directory path
#
find . -type f -print0 | while IFS= read -r -d '' filename; do echo "${filename##*/}"; done

# find media files (case-insensitive via -o)
#
find . -name "*.MOV" -o -name "*.mov" -print

# find illegal windows/smb path characters
#
find . -name "*[<>:\\|?*]*"

# find and delete files older than 7 days
#
find /path/to/directory -type f -mtime +7 -delete

# zsh case-insensitive globbing
#
print -l *(#i)text[p-r]*

# set default directory permissions for group 'apps'
#
sudo setfacl -d -m g:apps:rw- Staging

# format newline list into comma-separated values
#
paste -sd, names.txt
```

### File Transfer (rsync & rclone)
```bash
# rsync using a standard file list
#
rsync -avhP --files-from=list.txt /SRC/ /Volumes/DST/

# generate null-delimited list and sync via rsync (safe for spaces/special chars)
#
find . -name "*.pdf" -print0 > file_list.txt
rsync -avhP --from0 --files-from=file_list.txt /SRC/ /Volumes/DST/

# rsync directly to truenas over ssh
#
rsync -avh --progress /path/to/source/ user@truenas-ip:/mnt/pool/dataset/destination/

# rclone copy using a file list
#
rclone --files-from=file_list.txt copyto /path/to/source /Volumes/ShareName/destination --transfers 2 --progress
```

---

## Networking & DNS

### Interfaces, Routing & IPv6
```bash
# generate random ula prefix and subnet (e.g., 47f4ad5544 -> vlan 40, fd47:f4ad:5544:40::/64)
#
openssl rand 1000 | md5sum | cut -b 1-10

# linux interface, ipv6 neighbor, and routing inspection
#
ip -br a
ip -6 addr ls
ip -6 route ls
ip -6 neigh show
ip -6 rule show
ip -6 -o addr show dev br0 scope global permanent | awk '{print $4}'

# macos network interface and dns configuration
#
networksetup -listallnetworkservices
networksetup -setv6off [networkservice]
networksetup -setdnsservers "Wi-Fi" 127.0.0.1
dscacheutil -flushcache
```

### Connections, Sockets & Bandwidth
```bash
# monitor active interface traffic (macos)
#
nettop -m route -d -t wifi -t wired
nettop -m tcp
nettop -m route

# active socket listening & port checks
#
ss -tunap
ss -xap
lsof -i UDP@208.67.222.222
nc -vz clients.us2.crashplan.com 4287

# real-time bandwidth & speed tests
#
iftop -BP -i en0
networkQuality
iperf3 -s
iperf3 -c 192.168.128.192 -t 30
```

### Packet Capture (tcpdump)
```bash
# filter traffic by host and subnet
#
tcpdump -k -i any host 208.67.222.222
tcpdump -k -i any 'host 192.168.1.1 and not net 10.0.0.0/16'
tcpdump -i any ip6 host google.com -c4

# top mdns (port 5353) requesters on bridge interface
#
tcpdump -i br9 -nn -q -l "port 5353" -c 250 | awk '{print $3}' | cut -d. -f1-4 | sort | uniq -c | sort -nr
```

### DNS & mDNS Service Discovery
```bash
# macos dns-sd service browsing
#
dns-sd -B
dns-sd -B _hap._tcp local.
dns-sd -B _http._tcp local
dns-sd -B _services._dns-sd._udp local

# linux avahi mdns browsing
#
avahi-browse -a -r
avahi-browse -a -t
avahi-browse -d local

# public ip & resolver discovery via dig
#
dig +short myip.opendns.com @resolver1.opendns.com
dig +short CH txt whoami.cloudflare @1.1.1.1 -4
dig +short CH txt id.server @1.1.1.1 -4
dig +short o-o.myaddr.l.google.com txt @ns1.google.com
dig +short txt whoami.ds.akahelp.net

# reverse ptr lookups
#
dig -x 2607:f8b0:400a:808::200a +short
dig -x 2607:f8b0:400a:80d::200e -6

# nextdns diagnostics
#
curl -L https://test.nextdns.io
curl https://ping.nextdns.io/
sh -c "$(curl -s https://nextdns.io/diag)"
```

### HTTP, TLS & Webhooks
```bash
# check public ipv6 and cloudflare trace
#
curl -s6 https://ifconfig.co
curl https://1.1.1.1/cdn-cgi/trace

# inspect tls handshake details & query raw ipv6 host
#
curl -vL -s -o /dev/null https://example.com
curl -g -6 -k https://[fd80:4f0b:b0c:9:2a0:98ff:fe09:6dc4]:10443

# trigger ids/ips rules with synthetic user-agent
#
curl -4 -A "BlackSun" http://www.example.com

# scrypted camera snapshot webhook
#
curl http://scrypted.routeflap.iot:11080/endpoint/@scrypted/webhook/public/47/29d64c29189c3010/takePicture
```

---

## TrueNAS, Containers & Process Monitoring

### TrueNAS System & SMB
```bash
# restart mdns/avahi
#
midclt call service.restart mdns
journalctl -xeu avahi-daemon.service

# zfs arc & l2arc cache hit ratios
#
arc_summary | grep -i hit
arc_summary | grep -i l2

# check macos smb multichannel & share stats
#
smbutil multichannel -a -x
smbutil statshares -a

# set macos-friendly smb extra options via truenas cli
#
cli -> service smb update smb_options="fruit:metadata = stream\nfruit:model = MacSamba\nstrict sync = no\nstrict locking = no\nserver min protocol = SMB3_11"
```

### Docker & Caddy
```bash
# list running container names
#
docker ps --format '{{.Names}}'

# run ffprobe media tool inside ephemeral container
#
docker run -it --entrypoint ffprobe --rm -v /mnt/tank/media/eclipse/Content:/media linuxserver/ffmpeg

# validate caddyfile config using ephemeral container
#
docker run --rm --env-file /mnt/tank/apps/configs/caddy/.env -v /mnt/tank/apps/configs/caddy/Caddyfile:/etc/caddy/Caddyfile -v /mnt/tank/apps/configs/caddy:/config serfriz/caddy-cloudflare-ddns-security:latest caddy adapt --config /etc/caddy/Caddyfile --validate

# reload & extend running caddy container
#
docker exec caddy caddy reload --config /etc/caddy/Caddyfile
docker exec caddy caddy add-package github.com/caddyserver/transform-encoder

# orbstack status
#
sudo -u orb orb summary | jq
```

### System & Process Profiling
```bash
# process trees, filters, and stats
#
ps -efd | grep process_name
pstree -laT
pidstat -C dnsmasq 3
pidstat -u -d -p $(pgrep -d, qemu-system) 2

# cgroup and intel igpu utilization
#
sudo systemd-cgtop /machine.slice
intel_gpu_top
```

---

## UniFi Hardware & Network

### Switch & System Diagnostics
```bash
# console cli access via telnet loopback
#
ssh -> telnet localhost 2222 -> (cli)

# hardware sensors, arp, bridge fdb, and lldp
#
htop
/usr/bin/sensors
lldpcli
cat /proc/net/arp
bridge fdb show dev eth0
lsblk -o NAME,FSTYPE,SIZE,MOUNTPOINT
dmesg | grep -iE "sda|mmc|io error|ext4|squashfs"
cat /proc/mdstat

# switch port diagnostics and control
#
swctrl
swctrl port set up id <port>
swconfig dev switch0 port 0 set reset_mib
swconfig dev switch0 port 1 get link

# controller inform & firewall rules
#
mca-cli-op inject-inform-response '{"_type":"noop", "interval":20}'
ip6tables -t nat -6 -L UBIOS_PREROUTING_USER_HOOK 12
# ebtables
```

### Logs, Tracing & MongoDB
```bash
# filter unifi, matter/thread, and nextdns logs
#
journalctl -u unifi-core -u unifi --no-pager | grep -iE "meshcop|matter|thread"
journalctl -p warning..err -u nextdns
journalctl -p warning..err -b
tail -f /var/log/ulog/syslogemu.log

# trace ubios process calls
#
strace -f -e execve -p $(pidof ubios-udapi-server) 2>&1 | grep -E 'arping|ndisc6'

# query unifi mongodb database (e.g., teleport settings)
#
mongo --port 27117
use ace
db.setting.find({ key: "teleport"})

# for postgres database
#
psql -U postgres
  \l      # list databases
  \c <db> # connect
  \dt     # list tables
  \d <tb> # describe
  \q      # quit 
su postgres -s /bin/sh -c "psql -h /run/postgresql -p 5434 -d unifi-network"
  \c unifi-network
  \dt *.*vpn*
  DELETE FROM config.vpn_server_user_record WHERE vpn_type = 'WIREGUARD_SERVER';
```

---

## Git & GitHub Workflow

```bash
# authentication & cloning
#
gh auth login
gh repo clone RajibRashid/<repo> [directory]

# status & diff inspection
#
git remote -v
git status
git diff .
git diff --name-only .

# staging & committing
#
git add .
git commit -m "some change"
git push origin <branch>

# untrack cached files without local deletion
#
git rm -r --cached path/to/directory

# sync with upstream fork (maintain linear history)
#
git fetch upstream
git rebase upstream/master
git push origin master --force

# restore a specific file from commit history
#
git log --oneline -- system/vlan3-host-routing.sh
git restore --source=7a98bc8 -- system/vlan3-host-routing.sh
git add system/vlan3-host-routing.sh
git commit -m "restore system/vlan3-host-routing.sh"
git push origin main

# stash local changes to pull/rebase cleanly
#
git stash
git pull origin main --rebase
git stash pop
```
