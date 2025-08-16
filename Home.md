[Synopsis](https://github.com/djberg96/sctp-socket/wiki/Synopsis)

## Articles of Note

https://www.linuxjournal.com/article/9749

https://docs.oracle.com/cd/E19120-01/open.solaris/817-4415/sockets-19/index.html

https://grothoff.org/christian/teaching/2012/2097/sctp.pdf

## Docs

https://www.rfc-editor.org/rfc/rfc6458

## Ubuntu/Debian

`apt-get install libsctp-dev lksctp-tools`

You may also need:

`modprobe sctp`

Add 'dummy' to `/etc/modules` for local testing.

## SUSE

`zypper install lksctp-tools-devel`

## RHEL/CentOS/Fedora

Install necessary bits:
```
dnf install lksctp-tools-devel
dnf install kernel-modules-extra
```

Update modprobe config files:
```
sed -e '/blacklist sctp/s/^b/#b/g' -i /etc/modprobe.d/sctp-blacklist.conf
# The sctp_diag-blacklist.conf file may not exist, in which case just ignore this.
sed -e '/blacklist sctp/s/^b/#b/g' -i /etc/modprobe.d/sctp_diag-blacklist.conf
```

Then `sudo systemctl restart systemd-modules-load.service` (or reboot).

### Enable Auth Support

Run `sudo sysctl -w net.sctp.auth_enable=1`

or

Add `net.sctp.auth_enable = 1` to your sysctl.conf file.

## FreeBSD

`pkg install sctplib`

You must also add support for SCTP.

`sudo sysrc dld_list+=sctp`

OR

add `sctp_load="YES"` to the `/boot/loader.conf` file.

OR

`kldload sctp` for current session, but will not survive reboot

## Testing

On most flavors of Linux you can run the following commands to setup some dummy interfaces for testing purposes:

```
ip link add dummy1 type dummy
ip link add dummy2 type dummy

ip addr add 1.1.1.1/24 dev dummy1
ip addr add 1.1.1.2/24 dev dummy2

ip link set dummy1 up
ip link set dummy2 up

ip link show
```
I've also added a rake task that will do this for you.

On BSD flavors you can do something like this:

```
ifconfig lo1 create
ifconfig lo1 1.1.1.1/24 up
ifconfig lo2 create
ifconfig lo2 1.1.1.2/24 up
ifconfig -a
```