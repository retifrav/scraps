# Arch Linux

<!-- MarkdownTOC -->

- [Packages](#packages)
    - [Downgrading a package](#downgrading-a-package)
- [Locale](#locale)
    - [Add a russian xkb layout switch](#add-a-russian-xkb-layout-switch)
- [Display](#display)
    - [Screen tearing](#screen-tearing)
        - [NVIDIA settings](#nvidia-settings)
        - [gamescope](#gamescope)
- [Get window ID](#get-window-id)
- [Screenshots](#screenshots)
    - [maim](#maim)
- [Network](#network)
    - [Reconnect network connection](#reconnect-network-connection)
    - [DNS](#dns)
        - [NextDNS](#nextdns)
    - [VPN](#vpn)
        - [Using DNS server from office VPN](#using-dns-server-from-office-vpn)
        - [Disabling Kerberos DNS lookup](#disabling-kerberos-dns-lookup)
- [File types associations](#file-types-associations)
    - [Get MIME type for a file](#get-mime-type-for-a-file)
    - [Default application for MIME type](#default-application-for-mime-type)
- [Docker](#docker)
    - [Changing path to Docker data](#changing-path-to-docker-data)
    - [Claude Code](#claude-code)
    - [Passing GPU](#passing-gpu)
- [TeX](#tex)
- [Printer](#printer)
- [Applications](#applications)
    - [DaVinci Resolve](#davinci-resolve)
    - [VS Code](#vs-code)
        - [Gigantic UI](#gigantic-ui)
        - [Keyring for secrets](#keyring-for-secrets)
        - [Jupyter kernel](#jupyter-kernel)
    - [LibreOffice](#libreoffice)
    - [Steam](#steam)
        - [Unblocking the keyboard on exit](#unblocking-the-keyboard-on-exit)
    - [Firefox](#firefox)
        - [Auto-switching light/dark mode](#auto-switching-lightdark-mode)
- [Splitting CUE](#splitting-cue)

<!-- /MarkdownTOC -->

## Packages

Package manager is [pacman](/_linux/pacman.md).

### Downgrading a package

<https://wiki.archlinux.org/title/Downgrading_packages#Using_the_pacman_cache>

``` sh
$ pacman -Q openvpn
openvpn 2.7.3-1

$ ls -L1 /var/cache/pacman/pkg/openvpn*.zst
/var/cache/pacman/pkg/openvpn-2.6.16-1-x86_64.pkg.tar.zst
/var/cache/pacman/pkg/openvpn-2.6.17-1-x86_64.pkg.tar.zst
/var/cache/pacman/pkg/openvpn-2.6.18-1-x86_64.pkg.tar.zst
/var/cache/pacman/pkg/openvpn-2.6.19-1-x86_64.pkg.tar.zst
/var/cache/pacman/pkg/openvpn-2.7.0-1-x86_64.pkg.tar.zst
/var/cache/pacman/pkg/openvpn-2.7.1-1-x86_64.pkg.tar.zst
/var/cache/pacman/pkg/openvpn-2.7.2-1-x86_64.pkg.tar.zst
/var/cache/pacman/pkg/openvpn-2.7.3-1-x86_64.pkg.tar.zst

$ sudo pacman -U file:///var/cache/pacman/pkg/openvpn-2.7.0-1-x86_64.pkg.tar.zst
warning: downgrading package openvpn (2.7.3-1 => 2.7.0-1)
resolving dependencies...
looking for conflicting packages...

Packages (1) openvpn-2.7.0-1

Total Installed Size:   1.73 MiB
Net Upgrade Size:      -0.01 MiB

$ pacman -Q openvpn
openvpn 2.7.0-1

$ sudo micro /etc/pacman.conf
```
``` ini
IgnorePkg = openvpn
```

If you need to ignore more than one package, then list them separated with spaces (*or add more `IgnorePkg` lines*):

``` ini
IgnorePkg = openvpn freerdp
```

Ignored packages will be ignored on running updates:

``` sh
$ sudo pacman -Suy
# ...
:: Starting full system upgrade...
warning: freerdp: ignoring package upgrade (2:3.20.0-1 => 2:3.25.0-1)
warning: openvpn: ignoring package upgrade (2.6.17-1 => 2.7.3-1)
```

If you don't have desired older packages in your local cache, you can download them from the [archive](https://archive.archlinux.org/packages/o/openvpn/).

Regarding `freerdp` and `openvpn` specifically, before actually downgrading, check [this Kerberos thing](#disabling-kerberos-dns-lookup) first.

## Locale

<https://wiki.archlinux.org/title/Locale>

``` sh
$ locale --all-locales
C
C.utf8
en_US.utf8
POSIX
ru_RU.utf8

$ sudo nano /etc/locale.gen
```
``` sh
# ...
en_GB.UTF-8 UTF-8
# ...
#en_US.UTF-8 UTF-8
# ...
ru_RU.UTF-8 UTF-8
# ...
```
``` sh
$ sudo locale-gen

$ locale --all-locales
locale: Cannot set LC_CTYPE to default locale: No such file or directory
locale: Cannot set LC_MESSAGES to default locale: No such file or directory
locale: Cannot set LC_COLLATE to default locale: No such file or directory
C
C.utf8
POSIX
en_GB.utf8
ru_RU.utf8

$ printenv | grep -E '^(LANG|LC_)'
LANG=en_US.UTF-8
LC_TIME=C.UTF-8

$ sudo nano /etc/locale.conf
```
``` sh
LANG=en_GB.UTF-8
LC_TIME=C.UTF-8
```
``` sh
$ sudo reboot
```
``` sh
$ printenv | grep -E '^(LANG|LC_)'
LANG=en_GB.UTF-8
LC_TIME=C.UTF-8

$ locale --all-locales
C
C.utf8
en_GB.utf8
POSIX
ru_RU.utf8
```

### Add a russian xkb layout switch

To switch between keyboard languages by pressing `Alt` + `Shift`:

``` sh
$ localectl set-x11-keymap "us,ru" pc105 "" "grp:alt_shift_toggle"
```

That command will generate `/etc/X11/xorg.conf.d/00-keyboard.conf`. Or you can write it yourself:

``` ini
Section "InputClass"
    Identifier "system-keyboard"
    MatchIsKeyboard "on"
    Option "XkbLayout" "us,ru"
    Option "XkbModel" "pc105"
    Option "XkbOptions" "grp:alt_shift_toggle"
EndSection
```

Then reboot and it will work. Or you can try it out before rebooting:

``` sh
$ setxkbmap -layout us,ru -option "" -option grp:alt_shift_toggle
```

## Display

### Screen tearing

<https://wiki.archlinux.org/title/NVIDIA/Troubleshooting#Avoid_screen_tearing_on_Xorg>

If you are getting screen tearing on scrolling pages in web-browser or elsewhere, then you might need a compositor such as [picom](https://wiki.archlinux.org/title/Picom). To auto-start it in `~/.config/i3/config`:

``` sh
#exec --no-startup-id picom
exec --no-startup-id env __GL_SYNC_DISPLAY_DEVICE=DP-4 picom
```

And in its config `~/.config/picom.conf`:

``` sh
shadow = false;
fading = false;
frame-opacity = 1.0;

backend = "glx";

# set to `false` if NVIDIA should be handling that now with `ForceFullCompositionPipeline=On`
# (see the next section), otherwise this should be `true`
vsync = true;

unredir-if-possible = true;

use-damage = false;
xrender-sync-fence = false;
```

#### NVIDIA settings

If you get screen tearing even with picom, then you can try (*assuming you have two displays*):

``` sh
$ sudo pacman -S nvidia-settings

$ echo 'Just in case, check for existing `/etc/X11/xorg.conf` first'
$ sudo nvidia-xconfig
$ less /etc/X11/xorg.conf
$ sudo mv /etc/X11/xorg.conf /etc/X11/xorg.conf.d/20-nvidia.conf
$ sudo nano /etc/X11/xorg.conf.d/20-nvidia.conf
```
``` sh
Section "Device"
    Identifier     "Device0"
    Driver         "nvidia"
    VendorName     "NVIDIA Corporation"
    BoardName      "NVIDIA GeForce RTX 2080"
EndSection

Section "Screen"
    Identifier     "Screen0"
    Device         "Device0"
    Monitor        "Monitor0"
    DefaultDepth    24
    Option         "nvidiaXineramaInfoOrder" "DP-4"
    Option         "metamodes" "DP-3: nvidia-auto-select +0+0, DP-4: nvidia-auto-select +1920+0 {ForceFullCompositionPipeline=On}"
    SubSection     "Display"
        Depth       24
    EndSubSection
EndSection
```

If you'll also want to add `AllowGSYNCCompatible=On` - don't, as it can't be used together with `ForceFullCompositionPipeline` and also it works with only one display.

There will be more sections in the auto-generated config, but only `Device` and `Screen` are needed, the rest can be deleted. You can also query current settings to see that that hold after reboot:

``` sh
$ nvidia-settings --query CurrentMetaMode

  Attribute 'CurrentMetaMode' (your-hostname:0.0): id=50, switchable=yes, source=xconfig :: DPY-4: nvidia-auto-select @1920x1080 +0+0 {ViewPortIn=1920x1080, ViewPortOut=1920x1080+0+0}, DPY-5: nvidia-auto-select @3840x2160 +1920+0
  {ViewPortIn=3840x2160, ViewPortOut=3840x2160+0+0, ForceCompositionPipeline=On, ForceFullCompositionPipeline=On}
```

and also disable VSync in picom's `~/.config/picom.conf`:

``` sh
vsync = false;
```

or maybe just kill picom and never run it again. So far `ForceFullCompositionPipeline` is the only option that defeated screen tearing in my case. If you are going to stick to `ForceFullCompositionPipeline`, then do remember to:

- not enable VSync anywhere;
- use in-game FPS limiter/cap, if available (*and set it to your display refresh rate in Hz*);
    + if game has no FPS limiter in its settings, then you can set that limit with MangoHud:
        - either `MANGOHUD_CONFIG=fps_limit=60 mangohud %command%`;
        - or `fps_limit=60` in `~/.config/MangoHud/MangoHud.conf`;
- prefer borderless windows (*windowed fullscreen*), not fullscreen, because `ForceFullCompositionPipeline` cancels the usual advantage of exclusive fullscreen (*exclusive mode is normally preferred for lower latency via direct scanout, but `ForceFullCompositionPipeline` forces every frame through the driver's composition pipeline regardless*);
    + also on X11 the Proton/Wine games are windowed anyway, so setting fullscreen in game settings amounts to nothing(?);
    + but you might have to switch to fullscreen anyway, if a game has issues in other modes or/and fails to grab the mouse properly.

But what you don't know is that even though tearing/flickering is now gone, the GPU utilization will be about 30% even when idle, because with the pipeline forced the driver pushes each display's full frame through an extra compositing pass on every refresh, whether or not anything on screen changed, so there's a constant load even if you only have CLI terminals windows on your screens. You can confirm this by starting watching the wattage:

``` sh
$ nvidia-smi --query-gpu=utilization.gpu,pstate,clocks.current.graphics,power.draw --format=csv -l 1
```

and then disabling the pipeline:

``` sh
$ nvidia-settings --assign CurrentMetaMode="DP-3: nvidia-auto-select +0+0, DP-4: nvidia-auto-select +1920+0"
```

So here are numbers when it was enabled:

``` sh
29 %, P5, 705 MHz, 20.15 W
30 %, P5, 975 MHz, 22.49 W
34 %, P5, 975 MHz, 22.30 W
28 %, P5, 735 MHz, 21.32 W
28 %, P5, 645 MHz, 21.45 W
37 %, P5, 1110 MHz, 23.50 W
28 %, P5, 1110 MHz, 23.79 W
28 %, P5, 795 MHz, 22.00 W
28 %, P5, 705 MHz, 22.34 W
28 %, P5, 945 MHz, 23.44 W
36 %, P5, 945 MHz, 23.58 W
28 %, P5, 750 MHz, 20.32 W
27 %, P5, 660 MHz, 20.20 W
37 %, P5, 1080 MHz, 24.18 W
28 %, P5, 1080 MHz, 22.05 W
28 %, P5, 810 MHz, 20.65 W
29 %, P5, 720 MHz, 20.55 W
28 %, P8, 1110 MHz, 25.53 W
38 %, P0, 1380 MHz, 45.83 W
```

and these are with disabled:

``` sh
4 %, P8, 300 MHz, 14.81 W
6 %, P8, 300 MHz, 16.53 W
4 %, P8, 300 MHz, 16.16 W
6 %, P8, 300 MHz, 15.81 W
4 %, P8, 300 MHz, 15.91 W
6 %, P8, 300 MHz, 15.92 W
4 %, P8, 300 MHz, 16.23 W
6 %, P8, 300 MHz, 16.19 W
5 %, P8, 300 MHz, 15.95 W
6 %, P8, 300 MHz, 16.03 W
4 %, P8, 300 MHz, 21.30 W
12 %, P8, 300 MHz, 16.01 W
7 %, P8, 300 MHz, 16.05 W
9 %, P8, 300 MHz, 16.33 W
7 %, P8, 300 MHz, 14.30 W
9 %, P8, 300 MHz, 14.63 W
12 %, P8, 300 MHz, 14.88 W
```

so actually it is just about 10 W difference even though btop shows 30% GPU load, and then that is probably an acceptable sacrifice for defeating screen tearing. And actually picom was supposed to deal with this, but it didn't, so I set `vsync` in its config to `false`.

However, if you'd like to give picom another go, edit the `/etc/X11/xorg.conf.d/20-nvidia.conf` to remove `ForceFullCompositionPipeline`:

``` sh
Section "Device"
    Identifier     "Device0"
    Driver         "nvidia"
    VendorName     "NVIDIA Corporation"
    BoardName      "NVIDIA GeForce RTX 2080"
EndSection

Section "Screen"
    Identifier     "Screen0"
    Device         "Device0"
    Monitor        "Monitor0"
    DefaultDepth    24
    Option         "nvidiaXineramaInfoOrder" "DP-4"
    Option         "metamodes" "DP-3: nvidia-auto-select +0+0, DP-4: nvidia-auto-select +1920+0"
    SubSection     "Display"
        Depth       24
    EndSubSection
EndSection
```

and then in `~/.config/picom.conf`:

``` sh
backend = "glx";
vsync = true;
unredir-if-possible = true;
```

and in `~/.config/i3/config`:

``` sh
exec --no-startup-id env __GL_SYNC_DISPLAY_DEVICE=DP-4 picom
```

and reboot.

#### gamescope

You can also try using gamescope:

- <https://github.com/ValveSoftware/gamescope>
- <https://wiki.archlinux.org/title/Gamescope>

which is another potential remedy for screen tearing:

``` sh
$ sudo pacman -S gamescope
$ cat /sys/module/nvidia_drm/parameters/modeset
Y

$ gamescope -- vkcube
```

If you still have picom running, it should step away on its own because of the `unredir-if-possible = true` in the `~/.config/picom.conf`, otherwise kill its process. And also NVIDIA settings should not have `ForceCompositionPipeline` enabled at this point.

Then in the Launch Options of a Steam game:

``` sh
gamescope -W 3840 -H 2160 -r 60 --force-grab-cursor -f -- %command%
```

The `-r 60` is a frame limiter, so don't set it higher than the value supported by your display (*mine is 60 Hz, so I set `-r 60`*). And in game settings you should then either set maximum FPS to the same value or enable VSync (*if the game supports setting maximum FPS, then don't enable VSync too*). And maybe add `--adaptive-sync` if your display has VRR.

You can also install MangoHud and use it with gamescope as a parameter:

``` sh
$ sudo pacman -S mangohud
$ which mangoapp
$ mkdir ~/.config/MangoHud
$ micro ~/.config/MangoHud/MangoHud.conf
```
``` sh
preset=1,2,3
```

and add `--mangoapp` to the gamescope command to enable it:

``` sh
gamescope -W 3840 -H 2160 -r 60 --force-grab-cursor -f --mangoapp -- %command%
```

To switch between MangoHud presets in game use `Right Shift + F10`, and to hide/show MangoHud UI it is `Right Shift + F12`.

But in my case gamescope also did not help with the screen tearing, only `ForceFullCompositionPipeline` did. Although it might depend on a particular game, like for Vulkan it is `ForceFullCompositionPipeline`, while for OpenGL it could be gamescope (*or picom with `vsync = true`*).

## Get window ID

``` sh
$ wmctrl -l
0x0160000b  7 your-hostname btop
0x01c0000b  0 your-hostname wmctrl -l
0x01e00004  1 your-hostname xorg - List windows on command line - Ask Ubuntu — Firefox Developer Edition
0x02000003  2 your-hostname ~/.config/i3/config - Sublime Text
0x02400003  3 your-hostname ~/code/some/thing - Sublime Merge
0x02600006  4 your-hostname some.kdbx [Locked] - KeePassXC
0x02a00008  5 your-hostname 1.FM - Amsterdam Trance Radio - strm112.1.fm - Blank & Jones - Mind of the wonderful (Radio Edit) (Feat. Elles de Graaf) - Audacious
0x03000009  6 your-hostname OBS 32.0.2 - Profile: Untitled - Scenes: Untitled
0x02e00002  7     N/A FreeRDP: ec2-26-36-112-67.eu-north-1.compute.amazonaws.com
0x03a00002  0     N/A Cowboy Bebop 01 - Asteroid Blues.mkv - mpv

$ xprop -id 0x03a00002
```

## Screenshots

### maim

<https://wiki.archlinux.org/title/Screen_capture#maim>

``` sh
$ sudo pacman -S maim xdotool
```

Show a selection rectangle and save a screenshot of the selected area to the specified file:

``` sh
$ maim --select ~/Downloads/1.png
```

If you have only one display, you can delay the execution to give yourself time to switch to the window of interest:

``` sh
$ sleep 3; maim --select ~/Downloads/1.png
```

To save a screenshot of the active window:

``` sh
$ sleep 3; maim --window $(xdotool getactivewindow) ~/Downloads/1.png
```

## Network

### Reconnect network connection

``` sh
$ nmcli con
NAME                UUID                                  TYPE      DEVICE 
Wired connection 1  42c2658a-ee63-39cd-9ee4-7c5c41562dd9  ethernet  enp3s0 
lo                  8f45dc54-eb6d-41a0-aaf1-cbc3c8485da0  loopback  lo     
some                c1ca92df-ed53-48c3-bec5-869c8460adcf  vpn       --

$ nmcli con down id "Wired connection 1"
Connection 'Wired connection 1' successfully deactivated (D-Bus active path: /org/freedesktop/NetworkManager/ActiveConnection/4)
$ nmcli con up id "Wired connection 1"
Connection successfully activated (D-Bus active path: /org/freedesktop/NetworkManager/ActiveConnection/7)
```

### DNS

#### NextDNS

Put your profile settings into `/etc/systemd/resolved.conf.d/nextdns.conf`:

``` ini
[Resolve]
DNS=YOUR-NEXTDNS-IP4-SERVER-1#YOUR-PROFILE-ID.dns.nextdns.io
DNS=YOUR-NEXTDNS-IP6-SERVER-1#YOUR-PROFILE-ID.dns.nextdns.io
DNS=YOUR-NEXTDNS-IP4-SERVER-2#YOUR-PROFILE-ID.dns.nextdns.io
DNS=YOUR-NEXTDNS-IP6-SERVER-2#YOUR-PROFILE-ID.dns.nextdns.io
DNSOverTLS=yes
Domains=~.
```

The `Domains=~.` matters, because without it `resolved` also sends queries to whatever DNS server your router hands out over DHCP, so some lookups might skip NextDNS.

And then:

``` sh
$ sudo systemctl enable --now systemd-resolved
$ sudo ln -sf /run/systemd/resolve/stub-resolv.conf /etc/resolv.conf
$ sudo systemctl restart NetworkManager
```

Check the contents:

``` sh
$ less /etc/resolv.conf
```
``` sh
nameserver 127.0.0.53
options edns0 trust-ad
search .
```

That symlinked `/etc/resolv.conf` shouldn't really be needed, but some applications such as Steam read exactly that file directly, which is likely to be empty, so Steam wouldn't find any server, making the lookups fail with `-105` error.

Verify that it works:

``` sh
$ curl -sL https://test.nextdns.io | jq
{
  "status": "ok",
  "protocol": "DOT",
  "profile": "YOUR-PROFILE",
  "client": "YOUR-IP",
  "srcIP": "YOUR-IP",
  "destIP": "NEXTDNS-IP",
  "anycast": true,
  "server": "NEXTDNS-SERVER",
  "clientName": "unknown-dot",
  "deviceName": "YOUR-DEVICE-NAME",
  "deviceID": "YOUR-DEVICE-ID"
}
```

### VPN

#### Using DNS server from office VPN

If you have a DNS server in the office network, you might need to configure your OpenVPN connection to use it, especially if you already have [NextDNS](#nextdns) or similar. Assuming that your office DNS server IP is `10.200.0.53` and your office domain names are things like `wiki.our.company`, `teamcity.our.company`, `gitea.our.company` and so on, add the following to your OpenVPN config (*the one where you have your profile saved with certificate and other things*):

``` sh
$ sudo micro /etc/openvpn/client/work.conf
```
``` ini
dns server 1 address 10.200.0.53
dns server 1 resolve-domains our.company
dns server 1 transport plain
```

Then (re)connect and check that it worked:

``` sh
$ sudo openvpn --config /etc/openvpn/client/work.conf

$ resolvectl status tun0
Link 7 (tun0)
    Current Scopes: DNS
         Protocols: -DefaultRoute +LLMNR +mDNS -DNSOverTLS DNSSEC=no/unsupported
Current DNS Server: 10.200.0.53
       DNS Servers: 10.200.0.53
        DNS Domain: ~our.company
     Default Route: no

$ resolvectl query teamcity.our.company
teamcity.our.company: 10.200.0.10
```

#### Disabling Kerberos DNS lookup

You your RDP connection fails after a long series of something like:

``` sh
[ERROR][com.winpr.sspi.Kerberos] - [krb_log_context_encryption]: fn (Cannot find KDC for realm "YOUR-PC-HOSTNAME" [-1765328230])
[ERROR][com.winpr.sspi.Kerberos] - [krb5glue_get_init_creds]: krb5_init_creds_get (Cannot find KDC for realm "YOUR-PC-HOSTNAME" [-1765328230])
[ERROR][com.winpr.sspi.Kerberos] - [kerberos_AcquireCredentialsHandleA]: krb5glue_get_init_creds (Cannot find KDC for realm "YOUR-PC-HOSTNAME" [-1765328230])
[ERROR][com.freerdp.core.transport] - [transport_default_write]: BIO_should_retry returned an error: error:80000068:system library::Connection reset by peer
[ERROR][com.freerdp.core] - [transport_default_write]: ERRCONNECT_CONNECT_TRANSPORT_FAILED [0x0002000D]
[ERROR][com.freerdp.core.transport] - [transport_connect_nla]: NLA begin failed
[INFO][com.freerdp.codec] - [libavcodec_init]: Using VAAPI for accelerated H264 decoding
[INFO][com.freerdp.codec] - [libavcodec_init]: Using VAAPI for accelerated H264 decoding
[ERROR][com.winpr.sspi.Kerberos] - [krb_log_context_encryption]: fn (Cannot find KDC for realm "YOUR-PC-HOSTNAME" [-1765328230])
[ERROR][com.winpr.sspi.Kerberos] - [krb5glue_get_init_creds]: krb5_init_creds_get (Cannot find KDC for realm "YOUR-PC-HOSTNAME" [-1765328230])
[ERROR][com.winpr.sspi.Kerberos] - [kerberos_AcquireCredentialsHandleA]: krb5glue_get_init_creds (Cannot find KDC for realm "YOUR-PC-HOSTNAME" [-1765328230])
[ERROR][com.winpr.sspi.Kerberos] - [krb_log_context_encryption]: fn (Cannot find KDC for realm "YOUR-PC-HOSTNAME" [-1765328230])
[ERROR][com.winpr.sspi.Kerberos] - [krb5glue_get_init_creds]: krb5_init_creds_get (Cannot find KDC for realm "YOUR-PC-HOSTNAME" [-1765328230])
[ERROR][com.winpr.sspi.Kerberos] - [kerberos_AcquireCredentialsHandleA]: krb5glue_get_init_creds (Cannot find KDC for realm "YOUR-PC-HOSTNAME" [-1765328230])
[ERROR][com.freerdp.core.transport] - [transport_default_write]: BIO_should_retry returned an error: error:80000068:system library::Connection reset by peer
[ERROR][com.freerdp.core] - [transport_default_write]: ERRCONNECT_CONNECT_TRANSPORT_FAILED [0x0002000D]
[ERROR][com.freerdp.core.transport] - [transport_connect_nla]: NLA begin failed
[ERROR][com.freerdp.core] - [freerdp_connect]: freerdp_post_connect failed
```

Try disabling DNS lookup:

``` sh
$ sudo micro /etc/krb5.conf
```
``` ini
[libdefaults]
    # ...
    dns_lookup_kdc = false
    dns_lookup_realm = false
```

## File types associations

### Get MIME type for a file

``` sh
$ xdg-mime query filetype ./some.jpg
image/jpeg
```

### Default application for MIME type

``` sh
$ xdg-mime default mupdf.desktop application/pdf
$ xdg-mime default feh.desktop image/jpeg

$ less ~/.config/mimeapps.list

$ XDG_UTILS_DEBUG_LEVEL=2 xdg-mime query default image/jpeg
Checking /home/vasya/.config/mimeapps.list
feh.desktop
```

## Docker

``` sh
$ sudo pacman -S docker docker-buildx
$ sudo systemctl enable docker.socket 
$ sudo systemctl start docker.socket 
$ sudo systemctl status docker.socket 

$ sudo docker info
Client:
 Version:    29.1.1
 Context:    default
 Debug Mode: false
 Plugins:
  buildx: Docker Buildx (Docker Inc.)
    Version:  0.30.1
    Path:     /usr/lib/docker/cli-plugins/docker-buildx
```

Instead of `docker.socket` you can enable and start `docker.service`, but then it will be loaded/started on every boot, while the `docker.socket` variant is [supposed](https://github.com/moby/moby/issues/38373#issuecomment-447393517) to be starting only when you actually launch something Docker-related.

### Changing path to Docker data

Optionally, you might want to move Docker stuff to a different location:

``` sh
$ sudo systemctl stop docker.socket
$ ls -l /data
$ sudo mv /var/lib/docker /data/

$ sudo mkdir /etc/docker
$ sudo nano /etc/docker/daemon.json
```
``` json
{
    "data-root": "/data/docker"
}
```
``` sh
$ sudo systemctl start docker.socket 
$ sudo docker images
```

but that won't do much good, as it uses `containerd`, so the actual(?) data will be in `/var/lib/containerd/`, and if you try to change that following the [official documentation](https://docs.docker.com/engine/daemon/#configure-the-data-directory-location), then it will fail for example like this:

``` sh
Error response from daemon: rpc error: code = NotFound desc = blob sha256:560c09b53106f2a9f45100bb105a5eb87ddb7d547f275caba7f37ab9b574a2fa expected at /var/lib/containerd/io.containerd.content.v1.content/blobs/sha256/560c09b53106f2a9f45100bb105a5eb87ddb7d547f275caba7f37ab9b574a2fa: blob not found: not found
```

### Claude Code

A `Dockerfile`:

``` docker
FROM debian:trixie-slim

# without pipefail the `curl ... | bash` below would silently succeed when the download fails
SHELL ["/bin/bash", "-o", "pipefail", "-c"]

# ARG, not ENV - keeps DEBIAN_FRONTEND out of the runtime environment
ARG DEBIAN_FRONTEND=noninteractive

ENV TZ=Europe/Amsterdam \
    LANG=C.UTF-8 \
    DOTNET_CLI_TELEMETRY_OPTOUT=1 \
    DOTNET_NOLOGO=1

# base tooling first, because it changes least often
#
# the base image purges `/var/cache/apt` itself (`/etc/apt/apt.conf.d/docker-clean`),
# so `apt-get clean` is redundant, only need to remove package lists
RUN apt-get update \
    && apt-get install -y --no-install-recommends \
        bind9-dnsutils \
        build-essential \
        ca-certificates \
        chromium-headless-shell \
        cmake \
        curl \
        file \
        fontconfig \
        fonts-dejavu-core \
        fonts-liberation \
        git \
        git-lfs \
        gpg \
        jq \
        less \
        netcat-openbsd \
        openssh-client \
        openssl \
        p7zip-full \
        patch \
        pipx \
        postgresql-client \
        python3 \
        python3-venv \
        ripgrep \
        sqlite3 \
        tree \
        unzip \
        wget \
        zip \
    && rm -rf /var/lib/apt/lists/*

# the host directory mounted at `/home/claude` must be owned by `1234:1234`,
# otherwise Claude Code won't be able to write its own config
ARG UID=1234
ARG GID=1234
RUN groupadd -g ${GID} claude \
    && useradd -u ${UID} -g ${GID} -m -s /bin/bash claude \
    && mkdir -p /workspace \
    && chown claude:claude /workspace

# Claude Code is installed the last, because it changes most often
#
# the installer has no `--prefix`, but it is entirely $HOME-relative and writes
# an absolute `bin` symlink, so pointing HOME at the install prefix is enough,
# no moving or symlink rewriting required afterwards. It needs to stay out of
# `/home/claude` because that path is a bind mount at runtime, so anything installed
# there would be masked
#
# you can set `CLAUDE_VERSION` to `stable`, `latest` or an exact `x.y.z`
ARG CLAUDE_PREFIX=/opt/claude
ARG CLAUDE_VERSION=""
RUN mkdir -p "${CLAUDE_PREFIX}" \
    && curl -fsSL https://claude.ai/install.sh \
        | HOME="${CLAUDE_PREFIX}" bash -s -- ${CLAUDE_VERSION} \
    && ln -s "${CLAUDE_PREFIX}/.local/bin/claude" /usr/local/bin/claude \
    && rm -rf "${CLAUDE_PREFIX}"/.claude "${CLAUDE_PREFIX}"/.claude.json \
        "${CLAUDE_PREFIX}"/.cache "${CLAUDE_PREFIX}"/.npm \
    && HOME=/tmp claude --version \
    && rm -rf /tmp/.claude /tmp/.claude.json /tmp/.cache

USER claude

# ~/.local/bin is where pipx puts its shims, it lives in the mounted home, so it is appended
# instead of being prepended, so the image's tooling should win over whatever has accumulated
# in the persistent mapped home path
ENV PATH="${PATH}:/home/claude/.local/bin"

# https://code.claude.com/docs/en/data-usage#telemetry-services
ENV DISABLE_AUTOUPDATER=1 \
    DISABLE_ERROR_REPORTING=1 \
    DISABLE_TELEMETRY=1

WORKDIR /workspace

ENTRYPOINT ["claude"]
```

Building an image:

``` sh
$ sudo docker build . -f ./Dockerfile \
    -t claude:$(date +%Y-%m-%d-%H%M%S) \
    -t claude:latest
$ sudo dive claude
```

Folders (*with rootless Docker the [UID](/docker/index.md#uidgid-mapping) will be not `1234` but `101233`*):

``` sh
$ mkdir -p /data/claude/{.claude,workspace}
$ id
uid=1000(vasya) gid=1000(vasya) groups=1000(vasya)
$ sudo chown -R 1234:vasya /data/claude
```

Creating and running a container:

``` sh
$ sudo docker run --init -it --rm \
    --name claude \
    -v "/data/claude/home:/home/claude" \
    -v "$(pwd):/workspace" \
    claude
```

With native installer, because of the crutches to move it out of `~/.local/`, it will be spamming warnings, but it seems to work fine otherwise.

But actually this is not a very good set-up for Linux hosts, because `1234:1234` user won't be able to write files in paths mapped/mounted to container's `/workspace`, so you might need to build the image with `--build-arg UID="$(id -u)" --build-arg GID="$(id -g)`.

If you need to install some more packages without interrupting Claude session, then in a separate terminal:

``` sh
$ sudo docker exec -u root claude sh -c 'apt-get update && apt-get install -y --no-install-recommends libxrandr-dev libxinerama-dev libxcursor-dev libxi-dev libwayland-dev mesa-vulkan-drivers vulkan-validationlayers'
```

### Passing GPU

Install the NVIDIA Container Toolkit first:

``` sh
$ sudo pacman -S nvidia-container-toolkit
$ sudo nvidia-ctk runtime configure --runtime=docker
$ sudo systemctl restart docker
```
  
And then every time you create/run a container, do it with `--gpus all -e NVIDIA_DRIVER_CAPABILITIES=all` flags. The default capabilities are only(?) `compute` and `utility`, which leaves out the OpenGL/EGL libraries.

In compose this would be:

``` yml
deploy:
  resources:
    reservations:
      devices:
      - driver: nvidia
        count: all
        capabilities: [gpu]
````

plus that environment variable.

## TeX

<https://wiki.archlinux.org/title/TeX_Live>

``` sh
$ cd ~/Downloads/
$ wget https://mirror.ctan.org/systems/texlive/tlnet/install-tl-unx.tar.gz
$ tar -xvf ./install-tl-unx.tar.gz && rm ./install-tl-unx.tar.gz
$ cd ./install-tl-20260503/

$ mkdir -p ~/programs/texlive/2026

$ which perl
$ perl ./install-tl
```

It will launch a TUI installer, where you will need to change the base path to `~/programs/texlive/2026/` (*look at the paths it wants and adjust accordingly*).

You might also want to uncheck some packages, such as languages that you will never use.

After the installation is done, it will instruct you to set the `PATH` and other environment variables, which you can do in `~/.bashrc`:

``` sh
# TeX
export INFOPATH="/home/vasya/programs/texlive/2026/texmf-dist/doc/info:$INFOPATH"
export MANPATH="/home/vasya/programs/texlive/2026/texmf-dist/doc/man:$MANPATH"
export PATH="/home/vasya/programs/texlive/2026/bin/x86_64-linux:$PATH"
```

To verify that it all works, open a new shell and:

``` sh
$ cd /tmp && mkdir ./tx && cd $_
$ pdflatex small2e
$  ls -L1
small2e.aux
small2e.log
small2e.pdf
$ mupdf ./small2e.pdf
```

Updating:

``` sh
$ tlmgr update --list
$ tlmgr update --all
```

## Printer

Install and start CUPS:

``` sh
$ sudo pacman -S cups
$ sudo systemctl enable --now cups.service
```

Add the printer:

``` sh
$ sudo lpadmin -p Brother-HL-L2400DW -E -v ipp://192.168.1.50/ipp/print -m everywhere
```

where:

- `-p` - how this printer (*or rather its queue?*) will be called in your system;
- `-E` - must go after the `-p` - enables the printer and tells it to accept jobs;
- `192.168.1.50` - the printer's IP address in your network (*assigned with DHCP based on the printer's MAC address, right?*);
- `-m` - apparently, tells CUPS to query the printer and build the driver automatically.

Then make it default and print a test page:

``` sh
$ lpoptions -d Brother-HL-L2400DW
$ lp /usr/share/cups/data/testprint
```

## Applications

### DaVinci Resolve

Official instructions:

``` sh
$ cd ~/Downloads/
$ unzip ./DaVinci_Resolve_21.2.2_Linux.zip
$ chmod +x ./DaVinci_Resolve_21.2.2_Linux.run
$ sudo ./DaVinci_Resolve_21.2.2_Linux.run -i
```

It will install the application and will create the `.desktop` things.

Then if it fail to launch:

``` sh
$ /opt/resolve/bin/resolve 
/opt/resolve/bin/resolve: symbol lookup error: /usr/lib/libpango-1.0.so.0: undefined symbol: g_once_init_leave_pointer

$ cd /opt/resolve/libs/
$ mkdir old
$ mv ./libglib* ./libgio* ./libgmodule* ./old/

$ cd /opt/resolve/bin/
$ mkdir ./BlackmagicRawAPI
$ mv ../libs/libBlackmagicRawAPI.so ./BlackmagicRawAPI/
```

But that's all pointless, as the free version (*the one that is not Studio*) doesn't not support importing almost any videos. To uninstall it, run the installer again (*without `-i` this time*):

``` sh
$ sudo ./DaVinci_Resolve_21.2.2_Linux.run
```

Although you can try converting original video to something that it does support:

``` sh
$ ffmpeg -i input.mp4 -c:v dnxhd -profile:v dnxhr_hq -pix_fmt yuv422p -c:a pcm_s16le output.mov
```

but then you'll also need to render the output to DNxHR or ProRes with PCM audio and use FFmpeg to make the final H.264/AAC file.

### VS Code

#### Gigantic UI

If you only need it to work when launching from console, then in `~/.vscode-oss/argv.json`:

``` json
{
    "enable-crash-reporter": false,
    "force-device-scale-factor": 2
}
```

And if you need it to work when launching from [Rofi](https://github.com/davatorium/rofi) or some other launcher, then in `~/.config/code-flags.conf` (*and remove it in `argv.json`*):

``` sh
--force-device-scale-factor=2
```

#### Keyring for secrets

Trying to log-in to GitHub from VS Code will fail without a system secrets storage, and one of those is this:

``` sh
$ sudo pacman -S gnome-keyring libsecret seahorse
```

Launch `seahorse` and make sure that you have a keyring marked as default and that you know the password for it, otherwise re-create it.

Then in `~/.vscode-oss/argv.json` you need to specify `password-store`:

``` json
{
    "enable-crash-reporter": false,
    "password-store": "gnome-libsecret"
}
```

#### Jupyter kernel

If won't show neither kernels no virtual environments untill you add `enable-proposed-api` into `~/.vscode-oss/argv.json`:

``` json
{
    "enable-crash-reporter": false,
    "enable-proposed-api":
    [
        "ms-python.python",
        "ms-toolsai.jupyter"
    ]
}
```

### LibreOffice

<https://wiki.archlinux.org/title/LibreOffice>

The package and fonts:

``` sh
$ sudo pacman -S libreoffice-fresh \
    ttf-caladea \
    ttf-carlito \
    ttf-dejavu \
    ttf-liberation \
    ttf-linux-libertine-g \
    noto-fonts \
    adobe-source-code-pro-fonts \
    adobe-source-sans-fonts \
    adobe-source-serif-fonts
```

Disable splash screen:

``` sh
$ sudo micro /etc/libreoffice/sofficerc
```
``` ini
Logo=0
```

### Steam

#### Unblocking the keyboard on exit

When Steam exits it apparently removes all its virtual input devices, and that can "block" your actual keyboard. The reason is likely that your custom `setxkbmap` layout applies to devices that exist at the system start, but devices that appear later (*such as Steam virtual keyboards*) get Xorg's default keymap instead, and when the keyboard switches between devices with different keymaps, the window manager (*such as i3*) needs to re-register its bindings, and that is where it all brakes.

If you get blocked but have another computer to SSH from it to the blocked PC, run some checks:

``` sh
$ echo 'Make Xorg things available via SSH'
$ eval $(tr '\0' '\n' < /proc/$(pgrep -u $USER -x i3)/environ \
    | grep -E '^(DISPLAY|XAUTHORITY)=' \
    | sed 's/^/export /')

$ echo $DISPLAY $XAUTHORITY
:0 /home/vasya/.Xauthority

$ xinput list
⎡ Virtual core pointer                        id=2    [master pointer  (3)]
⎜   ↳ Virtual core XTEST pointer                  id=4    [slave  pointer  (2)]
⎜   ↳ Logitech G502 HERO Gaming Mouse             id=6    [slave  pointer  (2)]
⎜   ↳ Logitech G502 HERO Gaming Mouse Keyboard    id=7    [slave  pointer  (2)]
⎣ Virtual core keyboard                       id=3    [master keyboard (2)]
    ↳ Virtual core XTEST keyboard                 id=5    [slave  keyboard (3)]
    ↳ SONiX USB Keyboard                          id=8    [slave  keyboard (3)]
    ↳ Creative Technology Ltd Sound Blaster G3    id=9    [slave  keyboard (3)]
    ↳ audio-technica AT2020USB+ Consumer Control    id=10    [slave  keyboard (3)]
    ↳ Power Button                                id=11    [slave  keyboard (3)]
    ↳ Sleep Button                                id=12    [slave  keyboard (3)]
    ↳ Eee PC WMI hotkeys                          id=13    [slave  keyboard (3)]
    ↳ Logitech G502 HERO Gaming Mouse Keyboard    id=14    [slave  keyboard (3)]
```

Suppose your keyboard is `id=8`, test that it works:

``` sh
$ xinput test 8
```

...and press Ctrl on the blocked PC - your SSH session should get:

``` scala
key press   37
key release 37
```

so that really is your keyboard. Stop testing with `Ctrl + C` and query some things:

``` sh
$ setxkbmap -query
rules:      evdev
model:      pc105
layout:     us,ru
options:    grp:alt_shift_toggle

$ xmodmap -pm
xmodmap:  up to 4 keys per modifier, (keycodes in parentheses):

shift       Shift_L (0x32),  Shift_R (0x3e)
lock        Caps_Lock (0x42)
control     Control_L (0x25),  Control_R (0x69)
mod1        Alt_L (0x40),  Alt_R (0x6c),  Alt_L (0xcc),  Meta_L (0xcd)
mod2        Num_Lock (0x4d)
mod3        ISO_Level5_Shift (0xcb)
mod4        Super_L (0x85),  Super_R (0x86),  Super_L (0xce)
mod5        ISO_Level3_Shift (0x5c)
```

If `Super_L` and `Super_R` are there, then keymap is not a problem. Just in case, check that i3 isn't stuck in binding mode:

``` sh
$ i3-msg -t get_binding_state
{"name":"default"}
```

If it prints anything other than `{"name":"default"}`, run `i3-msg mode default` and try the keyboard again. Otherwise, get the logs:

``` sh
$ ls -lt ~/.local/share/xorg/ /var/log/Xorg* 2>/dev/null
-rw-r--r-- 1 root root 123245 Oct 18 11:41 /var/log/Xorg.0.log
-rw-r--r-- 1 root root  35650 Oct 18 11:04 /var/log/Xorg.0.log.old

$ grep -n -i -E 'grab|keyboard|SONiX' /var/log/Xorg.0.log | tail -30
# ...
1792:[  4083.208]   Printing all registered grabs of client pid 12823 i3
1793:[  4083.208]   Printing all registered grabs of client pid 12862 xscreensaver-systemd
# ...
1810:[  4083.208] End list of registered passive grabs
1811:[  4112.009] (II) Ungrabbing devices
1812:[  4112.009] Ungrabbing all devices; grabs listed below:
1813:[  4112.009] End list of ungrabbed devices
```

The `Ungrabbing all devices ...` section is empty, so nothing holds an active grab on the keyboard, and `Printing all registered grabs of client pid 12823 i3` is followed directly by the next client, so i3 has lost all of its key bindings and so it wasn't listening for any keys (*but the keyboard itself was probably fine and could still type into whatever window had focus, so be careful with that*).

Then restarting i3:

``` sh
$ i3-msg restart
```

should "unblock" the keyboard.

Not sure what could be a permanent solution here (*as it isn't enjoyable to restart i3 via SSH each time*), but since the mouse still works, then you can add a button to Polybar:

``` ini
; or `font-2`, if you already have `font-1`
font-1 = "DejaVu Sans:size=20;1"

; ...

modules-right cpu temperature i3-restart xkeyboard pulseaudio vpn systray date

; ...

[module/i3-restart]
type = custom/text
format-prefix = "i3 "
format-prefix-foreground = ${colors.primary}
label = ⟳
click-left = i3-msg restart
```

which you would then be able to click when i3/keyboard gets blocked again.

### Firefox

#### Auto-switching light/dark mode

Assuming you already have automatic appearance (*and a theme that supports light/dark modes?*). Also the instructions below (*as well as everything else in this document*) are for i3:

``` sh
$ sudo pacman -S darkman xdg-desktop-portal xdg-desktop-portal-gtk

$ mkdir ~/.config/darkman
$ micro ~/.config/darkman/config.yaml
```
``` yml
lat: 43
lng: 11
usegeoclue: false
portal: true
```
``` sh
$ mkdir ~/.config/xdg-desktop-portal/
$ micro ~/.config/xdg-desktop-portal/portals.conf
```
``` ini
[preferred]
default=gtk
org.freedesktop.impl.portal.Settings=darkman
```
``` sh
$ micro ~/.config/i3/config
```
``` sh
exec --no-startup-id dbus-update-activation-environment --systemd DISPLAY XAUTHORITY \
    && exec --no-startup-id systemctl --user start darkman.service
```

Then logout/login or run these manually:

``` sh
$ dbus-update-activation-environment --systemd DISPLAY XAUTHORITY
$ systemctl --user start darkman.service
$ systemctl --user restart xdg-desktop-portal
```

To test that it works:

``` sh
$ darkman set dark
$ darkman set light
```

and see how websites change appearance in Firefox.

You might also prefer relying on fixed times instead, such as turning `light` from 07:00 to 20:00. For that (*keep `usegeoclue` with `false` and*) remove `lat` and `lng`, which disables automatic transitions, and set the create the following script:

``` sh
$ mkdir ~/.local/bin
$ micro ~/.local/bin/darkman-schedule.sh
```
``` sh
#!/bin/sh

# light mode between these times, dark otherwise (HHMM, 24h),
# keep these in sync with `OnCalendar=` in `darkman-schedule.timer``
LIGHT_FROM=0700
DARK_FROM=2000

now=$(date +%H%M)
if [ "$now" -ge "$LIGHT_FROM" ] && [ "$now" -lt "$DARK_FROM" ]; then
    mode=light
else
    mode=dark
fi

# darkman may still be starting up at login, so retry briefly
for _ in 1 2 3 4 5; do
    darkman set "$mode" && exit 0
    sleep 1
done
echo "darkman-schedule: could not set $mode mode" >&2
exit 1
```
``` sh
$ chmod +x ~/.local/bin/darkman-schedule.sh
```

service:

``` sh
$ mkdir -p ~/.config/systemd/user
$ micro ~/.config/systemd/user/darkman-schedule.service
```
``` ini
[Unit]
Description=Set light/dark mode for the current time of the day
Wants=darkman.service
After=darkman.service

[Service]
Type=oneshot
ExecStart=%h/.local/bin/darkman-schedule.sh
```

and timer:

``` sh
$ micro ~/.config/systemd/user/darkman-schedule.timer
```
``` ini
[Unit]
Description=Switch between light and dark mode at fixed times

[Timer]
# keep these in sync with `LIGHT_FROM`/`DARK_FROM` in `darkman-schedule.sh`
OnCalendar=*-*-* 07:00:00
OnCalendar=*-*-* 20:00:00

[Install]
WantedBy=timers.target
```

And update `~/.config/i3/config`:

``` sh
exec --no-startup-id dbus-update-activation-environment --systemd DISPLAY XAUTHORITY \
    && systemctl --user start darkman-schedule.service
```

Enabled all that:

``` sh
$ systemctl --user daemon-reload
$ systemctl --user enable --now darkman-schedule.timer
$ systemctl --user start darkman-schedule.service
$ systemctl --user list-timers darkman-schedule.timer
```

## Splitting CUE

``` sh
$ sudo pacman -S cuetools flac

$ cd ~/programs/
$ git clone https://aur.archlinux.org/shntool.git
$ cd shntool
$ makepkg -si

$ cd /path/to/music/album/
$ shnsplit -f ./Kid\ Rock\ -\ The\ History\ of\ Rock.cue \
    -o flac \
    -t "%p - %t" \
    Kid\ Rock\ -\ The\ History\ of\ Rock.flac
```
