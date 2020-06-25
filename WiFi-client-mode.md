# Warning
This is only for advanced users with experience on the Linux command line. Do not do this if you are not absolutely aware of what you are doing! Also, this is written for an older version of Stratux and needs to be adapted accordingly.
- With this, you will NOT be able to change your IP address on the web interface any more
- Application expecting Flarm-NMEA on 192.168.1.1 will most likely not be able to connect any more
- Make sure you do this setup while you are connected to the Pi via an ethernet cable. Otherwise you will lose access to it if things don't work as expected.
- Stratux will usually not be able to determine the client's IP address automatically. You will have to enter it as a static host in the web interface.
- After a Stratux software update, some or all of this configuration might be gone and might have to be redone.

# Configuration
There are three ways to get this working:
- A simple, static configuration - you configure as client and that's it
- A simple configuration with automatic switching by using a second WiFi device (recommended)
- An advanced configuration that let's you enable/disable client/hotspot mode via an external switch connected to the RasPi pins.

## Simple, static configuration
Create a file /root/wpa_supplicant.conf with this content, modify to your needs:
```
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev

network={
    ssid="AndroidAP"
    psk="password12345"

}
 
network={
    ssid="HomeWifi"
    psk="password3456"
}
```
Edit /etc/network/interfaces and change the section for iface wlan0:
```
auto wlan0
allow-hotplug wlan0
iface wlan0 inet manual
        wpa-roam /root/wpa_supplicant.conf

iface default inet dhcp
```
After a reboot, the Pi should connect in client mode.
Important: If you change any WiFi settings in the web interface, your /etc/network/interfaces will be reverted!

## Multiple WiFi sticks
Advantage of this configuration is, that you get maximum flexibility. The Stratux will still provide a hotspot, but will additionally connect as a client to a specific WiFi.

Plug in a Wifi adapter that is known to work with the Raspberry PI. I am personally using the Edimax EW-7811Un, which is available in a small form factor that doesn't block many USB ports.
If you are using the internal GPS with a large antenna, you might want to CAREFULLY clip off one edge of its PCB to make everything fit. I am not liable for any damage you do.

Create /root/wpa_supplicant.conf as above
We need to make sure, that the internal Wifi always creates the AP and the external one is the client mode. To do so, we need to edit /etc/udev/rules.d/70-persistent-net.rules and add an entry for each interface:
```
SUBSYSTEM=="net", ACTION=="add", DRIVERS=="?*", ATTR{address}=="74:da:38:*", ATTR{dev_id}=="0x0", ATTR{type}=="1", KERNEL=="wlan*", NAME="wlan1"
SUBSYSTEM=="net", ACTION=="add", DRIVERS=="?*", ATTR{address}=="b8:27:eb:*", ATTR{dev_id}=="0x0", ATTR{type}=="1", KERNEL=="wlan*", NAME="wlan0"
```
Where the ATTR{address} is to be replaced by the mac address of your interfaces. The above SHOULD work on the RPi2B and the aforementioned Edimax dongle - but please double check that the addresses match the prefix in the configuration file.

Now modify /etc/network/interfaces and add a new section for wlan1:
```
allow-hotplug wlan1
iface wlan1 inet manual
     wpa-roam /root/wpa_supplicant.conf
iface default inet dhcp
```
If you want to be able to change the hotspot IP/SSID/Password via the web interface in the future, make sure you apply the same to /etc/network/interfaces.template

You can test your configuration using `ifup wlan1` and `ifdown wlan1` commands.

### Rudimentary automatic host detection (optional)
As mentioned above, you will have to add the hosts that should receive GDL90 to the static host list in the web interface. This script can in many cases fix this automatically by using the ARP protocol.
What it does: Check the output of the arp command and write everything to /etc/stratux-static-hosts.conf, which is read by the Stratux service in regular intervals.
With this, you only need to open the web interface on the device that should receive GDL90 once and that's it.
Test it by running it manually on the command line, or run it automatically from /etc/rc.local (by passing the -d parameter for daemon mode) on boot:
```
#!/usr/bin/python
import subprocess 
import time
import shutil
import os
import sys

if len(sys.argv) > 1 and sys.argv[1] == '-d':
  if os.fork():
    sys.exit()

abspath = os.path.abspath(__file__)
dname = os.path.dirname(abspath)
os.chdir(dname)

last_hosts = []
def update_hosts():
  global last_hosts
  my_ips_all = subprocess.check_output('hostname -I', shell=True).split(' ')
  hosts = subprocess.check_output('arp -a -n | cut -d "(" -f2 | cut -d ")" -f 1', shell=True).split('\n')

  hosts = sorted(set(hosts))
  if hosts == last_hosts:
    return
  last_hosts = hosts
  i = 0
  with open('/etc/stratux-static-hosts.conf', 'w') as f:
    for h in hosts:
      if h.count('.') == 3 and h not in my_ips_all:
        f.write(h + ' ' + str(i) + '\n')
        i += 1

while True:
  update_hosts()
  time.sleep(30)
```

## Advanced configuration with switch
TODO