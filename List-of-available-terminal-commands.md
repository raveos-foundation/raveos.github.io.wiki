# **List of available terminal commands**
help - list available commands

net - configure network interfaces

auth - set/change worker id and/or password

status - show worker status

restart - reboot worker

shutdown - shutdown worker

rds [sec] - reboot worker with delayed start (default timeout 60 seconds)

miner - show miner

stop - stop miner

start - start miner

log-on - enable system log writing directly to your drive

log-off - disable system log writing directly to your drive

swap-on - enable swap

swap-off - disable swap

list-tz - list of time zones

set-tz - setup worker time zone

clear-miners - remove all miners

clear-logs - remove all miner logs

fix-fs - check and try fix filesystem

crs-on - enable CRS (PCI large BAR)

crs-off - disable CRS (PCI large BAR)

resize-os - expanding disk partitions to use all the available disk space

upgrade ["version or os\_build-app\_build"] (default: latest) - system update. Example: upgrade, upgrade "latest", upgrade "1.0.25", upgrade "8666-1952"

vpn-start - starting VPN service (OpenVPN, Wireguard VPN)

vpn-stop - stopping VPN service (OpenVPN, Wireguard VPN)

fan-check - re-init CoolBox and Donnager autofan boards

trm-mode [value] - set kernel parameters for TeamRedMiner (R - enable R-mode, C - enable C-mode, reset - reset parameters)

amd-opencl-20.40 install - OpenCL (PAL) driver installation from driver package 20.40 for AMD Vega/Navi/BigNavi cards. !!! Recommended only for those miners that do not support OpenCL ROCm drivers. For example, Lolminer does not support ROCm for Vega cards

amd-opencl-20.40 uninstall - removes OpenCL (PAL) driver from driver package 20.40 for AMD Vega/Navi/BigNavi cards

coolbox-flash [path\_to\_firmware]  - updates Coolbox autofan firmware. Example: coolbox-flash /tmp/m328p\_1031\_1153\_mem.hex

fan-check -re-initialize Coolbox and Donnager autofans