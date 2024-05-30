[Synopsis](https://github.com/djberg96/sctp-socket/wiki/Synopsis)

## Articles of Note

https://www.linuxjournal.com/article/9749

https://docs.oracle.com/cd/E19120-01/open.solaris/817-4415/sockets-19/index.html

https://grothoff.org/christian/teaching/2012/2097/sctp.pdf

## Ubuntu

`sudo apt-get install libsctp-dev lksctp-tools`

Add 'dummy' to `/etc/modules` for local testing.

## SUSE

`sudo zypper install lksctp-tools-devel`

## RHEL/CentOS/Fedora

Install necessary bits:
```
dnf install lksctp-tools
dnf install kernel-modules-extra
```

Update modprobe config files:
```
sed -e '/blacklist sctp/s/^b/#b/g' -i /etc/modprobe.d/sctp-blacklist.conf
sed -e '/blacklist sctp/s/^b/#b/g' -i /etc/modprobe.d/sctp_diag-blacklist.conf
```

Then `sudo systemctl restart systemd-modules-load.service` (or reboot).
