([source](http://www.dodgycoder.net/2015/02/setting-up-bonjourzeroconfmdnsnsd.html))
      
      # Get superuser privileges
      sudo su
      
      # Change the host name of your Raspberry Pi from "raspberrypi" to "garagedoor"
      # Reference: http://www.howtogeek.com/167195/how-to-change-your-raspberry-pi-or-other-linux-devices-hostname/
      
      sudo nano /etc/hosts            # <== Replace raspberrypi with garagedoor
      sudo nano /etc/hostname         # <== Replace raspberrypi with garagedoor
      
      sudo /etc/init.d/hostname.sh    # Commit the changes. 
      sudo reboot                     # Reboot
      
      # Install the mDNS implementation - avahi
      # Reference: http://www.howtogeek.com/167190/how-and-why-to-assign-the-.local-domain-to-your-raspberry-pi/
      # Get superuser privileges
      sudo su
      
      # Update the package sources
      apt-get update
      
      # Ugrade the packages
      apt-get upgrade
      
      # Install the mDNS implementation - avahi
      sudo apt-get install avahi-daemon


Note: If instalation fails, change repositories and update aptitude.

### Config
Go to `/etc/avahi/services/`  create a new file `name.service` with `name` whatever. Fill it with:

      <?xml version="1.0" standalone='no'?><!--*-nxml-*-->
      <!DOCTYPE service-group SYSTEM "avahi-service.dtd">
      <service-group>
            <name replace-wildcards="yes">%h</name>
            <service>
                <type>_serviceType._tcp</type>
                <port>5598</port>
            </service>
      </service-group>


Relaunch avahi's daemon `sudo avahi-daemon --reload` and the service will be running now. 

Test it using avahi-discover. You will see a list of service types with hosts that has this types in local network

DOC:
http://manpages.ubuntu.com/manpages/lucid/man8/avahi-daemon.8.html
http://manpages.ubuntu.com/manpages/lucid/man5/avahi.service.5.html
http://manpages.ubuntu.com/manpages/lucid/man5/avahi-daemon.conf.5.html