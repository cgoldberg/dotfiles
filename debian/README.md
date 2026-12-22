# Debian Configuration

----

## Add package sources

- remove `/etc/apt/sources.list` if it exists (old format)
- update or add `/etc/apt/sources.list.d/debian.sources`:

```
Types: deb deb-src
URIs: https://deb.debian.org/debian/
Suites: trixie trixie-updates trixie-backports
Components: main non-free-firmware contrib non-free
Enabled: yes
Signed-By: /usr/share/keyrings/debian-archive-keyring.pgp

Types: deb deb-src
URIs: https://deb.debian.org/debian-security/
Suites: trixie-security
Components: main non-free-firmware contrib non-free
Enabled: yes
Signed-By: /usr/share/keyrings/debian-archive-keyring.pgp
```

----

## Update kernel to backports version

```
sudo apt install -t trixie-backports linux-image-amd64 linux-headers-amd64
```

----

## Enable zswap

- install:
  - `sudo apt install zram-tools`
- enable:
  - `sudo systemctl enable --now zramswap.service`
- adjust swappiness:
  - set:
    - `echo "vm.swappiness=20" | sudo tee /etc/sysctl.d/99-swappiness.conf`
  - apply:
    - `sudo sysctl -p /etc/sysctl.d/99-swappiness.conf`
  - verify:
    - `cat /proc/sys/vm/swappiness`

----

## Disable automatic updates

```
sudo apt remove --purge unattended-upgrades
sudo systemctl stop apt-daily.service
sudo systemctl mask apt-daily.service
sudo systemctl mask apt-daily.timer
sudo systemctl stop apt-daily-upgrade.service
sudo systemctl mask apt-daily-upgrade.service
sudo systemctl mask apt-daily-upgrade.timer
```

----

## Install packages

```
sudo apt install \
    audacious bash-completion build-essential cifs-utils curl git gvfs-backends \
    htop libfuse2 nano pavucontrol pulseaudio-utils python-is-python3 smplayer

```

----

## Remove packages

```
sudo apt remove --purge \
    bluez* cups* apache* libreoffice* sane* blueman bolt \
    evolution-data-server modemmanager
```

(this removes cellular data, print services, scanner utilities,
bluetooth support, thunderbolt support, etc)

----

## Disable GNOME autostart applications

```
mkdir -p ~/.config/autostart

for file in \
  geoclue-demo-agent.desktop \
  org.gnome.SettingsDaemon.Wwan.desktop \
  org.gnome.SettingsDaemon.Sharing.desktop \
  org.gnome.SettingsDaemon.Smartcard.desktop \
  org.gnome.SettingsDaemon.PrintNotifications.desktop \
  xdg-user-dirs.desktop \
  xdg-user-dirs-kde.desktop
do
  if [ -f "/etc/xdg/autostart/$file" ]; then
    cp "/etc/xdg/autostart/${file}" ~/.config/autostart/
    sed -i '/^Hidden=/d' ~/.config/autostart/"${file}"
    echo 'Hidden=true' >> ~/.config/autostart/"${file}"
    echo "Disabled: ${file}"
  fi
done
```

----

## Install Flatpak support

- install Flatpak:
  - `sudo apt install flatpak`
- add Flathub repository:
  - `flatpak remote-add --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo`
- reboot
- install Flatseal:
  - `flatpak install flathub com.github.tchx84.Flatseal`

----

## Use Nemo file manager

- install:
  - `sudo apt install nemo`
- open directories with Nemo:
  - `xdg-mime default nemo.desktop inode/directory application/x-gnome-saved-search`

----

## Install extra fonts

```
sudo apt install \
    fonts-hack fonts-inconsolata fonts-noto fonts-ubuntu fonts-ubuntu-console
```

----

## Configure PipeWire to allow sample-rate switching

- make a config directory:
  - `mkdir -p ~/.config/pipewire/pipewire.conf.d`
- create new config file:
  - `~/.config/pipewire/pipewire.conf.d/10-audio.conf`
- config file contents:

```
context.properties = {
    default.clock.allowed-rates = [
        44100
        48000
        88200
        96000
        176400
        192000
        352800
        384000
    ]
}
```

- restart services:
  - `systemctl --user restart pipewire pipewire-pulse wireplumber`

----

## Install dependencies for building Python with all optional modules

```
sudo apt build-dep python3
sudo apt install \
    build-essential checkinstall curl gdb inetutils-inetd lcov lzma \
    pkg-config python-dev-is-python3 python3-dev tk-dev uuid-dev xz-utils \
    zlib1g-dev libbz2-dev libdb-dev libexpat1-dev libffi-dev \
    libgdbm-compat-dev libgdbm-dev libjpeg-dev libkrb5-dev \
    liblzma-dev libmpdec-dev libncurses-dev libnsl-dev libpng-dev \
    libreadline-dev libsqlite3-dev libssl-dev libtiff-dev libtirpc-dev \
    libwebp-dev libx11-dev libxext-dev libxmlsec1-dev libxrender-dev \
    libxtst-dev libzstd-dev
```

----

## Build alternate Python versions

- install pyenv:
  - `curl -fsSL https://pyenv.run | bash`
- build/install latest release of python major versions (from source with optimizations):
  - `update-pyenv`

----

## Install/Configure GNOME Shell extensions

- install:
  - `sudo apt install gnome-shell-extensions gnome-shell-extension-manager`
- add system extensions:
  - Native Window Placement
- add user-installed extensions:
  - Astra Monitor
  - Dash to Panel
  - Quick Shutdown

----

## Set systemd log limits and retention

- create directory for persistent logs if it doesn't exist:

```
sudo mkdir -p /var/log/journal
sudo systemd-tmpfiles --create --prefix /var/log/journal
```

- set in `/etc/systemd/journald.conf`:

```
[Journal]

# Storage
Storage=persistent
Compress=yes
Seal=yes
SplitMode=none

# Persistent disk usage
SystemMaxUse=2G
SystemKeepFree=5G
SystemMaxFileSize=200M
SystemMaxFiles=20
MaxRetentionSec=7day

# Runtime (RAM) logs
RuntimeMaxUse=400M
RuntimeKeepFree=300M
RuntimeMaxFileSize=100M
RuntimeMaxFiles=10

# Durability
SyncIntervalSec=2m

# Rate limiting
RateLimitIntervalSec=30s
RateLimitBurst=10000

# Forwarding
ForwardToSyslog=no
ForwardToKMsg=no
ForwardToConsole=no
ForwardToWall=no

# Log levels
MaxLevelStore=info
MaxLevelSyslog=info
MaxLevelKMsg=info
MaxLevelConsole=info
MaxLevelWall=emerg
```

- restart logging service (or reboot):

```
sudo systemctl restart systemd-journald
```

----

## Configure bootloader (grub)

- edit `/etc/default/grub`
  - reduce timeout:
    - set `GRUB_TIMEOUT=2`
  - set kernel command-line parameters:
    - remove boot splash screen
      - find `GRUB_CMDLINE_LINUX_DEFAULT`, and remove `splash`
    - hide kernel messages
      - find `GRUB_CMDLINE_LINUX_DEFAULT`, and add `quiet`
    - disable autosuspend for all USB devices
      - find `GRUB_CMDLINE_LINUX_DEFAULT`, and add `usbcore.autosuspend=-1`
    - final kernel parameters should be:
      - `GRUB_CMDLINE_LINUX_DEFAULT="quiet usbcore.autosuspend=-1"`
  - update grub:
    - `sudo update-grub`
  - reboot

- after reboot, check USB autosuspend status with:

```
cat /proc/cmdline | grep usbcore
cat /sys/module/usbcore/parameters/autosuspend
```

----

## Disable Energy Efficient Ethernet so network doesn't go to sleep

- install:
  - `sudo apt install ethtool`
- find the active ethernet interface:
  - `ip -br link`
- assuming `eno1` is the interface, check status:
  - `sudo /usr/sbin/ethtool --show-eee eno1 | grep 'EEE status'`
- if it is "active", create a systemd unit to disable it:

```
sudo tee /etc/systemd/system/disable-eee@.service <<'EOF'
[Unit]
Description=Disable EEE on %i
After=network.target

[Service]
Type=oneshot
ExecStart=/usr/sbin/ethtool --set-eee %i eee off

[Install]
WantedBy=multi-user.target
EOF
```

- enable it for the interface: `sudo systemctl enable disable-eee@eno1`
- after reboot, check status: `sudo /usr/sbin/ethtool --show-eee eno1 | grep 'EEE status'`
- it should be "disabled"

----

## Setup firewall

- install:
  - `sudo apt install ufw`
- configure:
  - reset configuration
  - set default policy to allow all outgoing traffic
  - set default policy to deny all incoming traffic
  - allow inbound loopback (lo) traffic
  - allow DHCP for IPv4 from router (UDP, remote port 67 to local port 68)
  - enable firewall
  - check status

```
sudo ufw --force reset
sudo ufw default allow outgoing
sudo ufw default deny incoming
sudo ufw allow in on lo
sudo ufw allow in from 10.0.0.1 port 67 to any port 68 proto udp
sudo ufw --force enable
sudo ufw status verbose
```

----

## Configure custom DNS

- install:
  - `sudo apt install systemd-resolved`
- find NetworkManager connection name:
  - `nmcli connection show` (name will be something like `Wired connection 1`)
- ensure NetworkManager doesn’t inject other DNS:

```
nmcli connection modify "Wired connection 1" ipv4.ignore-auto-dns yes
nmcli connection modify "Wired connection 1" ipv6.ignore-auto-dns yes
```

- set in `/etc/systemd/resolved.conf`:

```
[Resolve]
DNS=1.1.1.1#cloudflare-dns.com 1.0.0.1#cloudflare-dns.com 2606:4700:4700::1111#cloudflare-dns.com 2606:4700:4700::1001#cloudflare-dns.com
FallbackDNS=8.8.8.8#dns.google 8.8.4.4#dns.google 2001:4860:4860::8888#dns.google 2001:4860:4860::8844#dns.google
DNSOverTLS=yes
DNSStubListener=yes
LLMNR=no
MulticastDNS=no
ReadEtcHosts=yes
```

- restart service:
  - `sudo systemctl restart systemd-resolved`

- verify:
  - `resolvectl status`

----

## Disable Avahi

- Avahi:
  - `sudo systemctl disable --now avahi-daemon`

----

## Set mount options for main disk

- set mount options in `/etc/fstab` to:

```
defaults,relatime,errors=remount-ro
```

----

## Mount NAS at boot

- create mount points:

```
sudo mkdir -p /mnt/bitz
sudo chmod 755 /mnt/bitz
sudo mkdir -p /mnt/bytez
sudo chmod 755 /mnt/bytez
```

- create `/root/.smbcredentials`:

```
username=cgoldberg
password=secret
```

- secure it:

```
sudo chmod 600 /root/.smbcredentials
```

- set in `/etc/fstab`:

```
//10.0.0.5/public /mnt/bitz cifs credentials=/root/.smbcredentials,relatime,nofail,serverino,nosharesock,_netdev,cache=strict,actimeo=60,gid=1000,uid=1000,file_mode=0664,dir_mode=0775,iocharset=utf8  0  0
```

----

## Use DKMS driver for Realtek RTL8125 ethernet adapters

Bosgame ARB19D-03 has 2 Realtek RTL8125 2.5GbE controllers. We can use the Debian packaged version
of the Realtek r8125 driver instead of the generic r8169 driver in the Linux kernel.

- install the DKMS driver

```
sudo apt install dkms r8125-dkms
```

- verify the driver built successfully:

```
sudo dkms status
sudo modinfo r8125 | head
```

- prevent r8169 from loading:

```
echo 'blacklist r8169' | sudo tee /etc/modprobe.d/blacklist-r8169.conf
```

- ensure r8125 loads at boot

```
echo r8125 | sudo tee /etc/modules-load.d/r8125.conf
```

- rebuild initramfs:

```
sudo update-initramfs -u
```

- reboot:

```
sudo reboot
```

- verify both adapters

```
lspci -nnk | grep -A 4 -i ethernet
sudo ethtool -i eno1
sudo ethtool -i enp4s0
```

- both should report:

```
driver: r8125
```

----

## Rotate GNOME wallpaper on a timer

- create the service: `~/.config/systemd/user/random-wallpaper.service`:

```
[Unit]
Description=Set a random GNOME wallpaper

[Service]
Type=oneshot
ExecStart=%h/bin/random-wallpaper
```

- create the timer `~/.config/systemd/user/random-wallpaper.timer`:

```
[Unit]
Description=Change wallpaper every 10 minutes

[Timer]
OnStartupSec=5s
OnUnitActiveSec=10min

[Install]
WantedBy=timers.target
```

- enable it:

```
systemctl --user daemon-reload
systemctl --user enable --now random-wallpaper.timer
```

- try it:

```
systemctl --user start random-wallpaper.service
```

----

## Add managed policy for Chromium browser

un-enshittify, remove AI features, add privacy hardening

- create a managed policy:

```
sudo mkdir -p /etc/chromium/policies/managed
sudo touch /etc/chromium/policies/managed/managed_policies.json
```

- set in `managed_policies.json` (must be valid JSON, no comments):

```
{
  "AIModeSettings": 1,
  "AutofillGenAiSettings": 2,
  "BackgroundModeEnabled": false,
  "BrowserSignin": 0,
  "BuiltInDnsClientEnabled": true,
  "CreateThemesSettings": 2,
  "DevToolsGenAiSettings": 2,
  "DnsOverHttpsMode": "secure",
  "DnsOverHttpsTemplates": "https://cloudflare-dns.com/dns-query",
  "DefaultBrowserSettingEnabled": false,
  "GeminiSettings": 1,
  "GenAILocalFoundationalModelSettings": 1,
  "HelpMeWriteSettings": 2,
  "HistorySearchSettings": 2,
  "MetricsReportingEnabled": false,
  "PasswordLeakDetectionEnabled": false,
  "PasswordManagerEnabled": false,
  "SafeBrowsingDeepScanningEnabled": false,
  "SafeBrowsingProtectionLevel": 0,
  "SafeBrowsingSurveysEnabled": false,
  "SearchContentSharingSettings": 1,
  "SearchSuggestEnabled": false,
  "SmartTabSharingSettings": 1,
  "SyncDisabled": true,
  "TabCompareSettings": 2,
  "ThirdPartyAiChatSettings": 1,
  "TryOnYouSettings": 2,
  "UrlKeyedAnonymizedDataCollectionEnabled": false,
  "VoiceTypingSettings": 2,
}
```

- verify policies are enabled (status "OK"): [chrome://policy](chrome://policy)
- lookup settings for each policy at:
  [https://chromeenterprise.google/policies/?policy=<policy>](https://chromeenterprise.google/policies/?policy=<policy>)
