## Preconfig:
Rocky Linux server with apache installed.

---
## Installing Mod_Evasive

Since mod_evasive is not packaged in the rocky linux repositories, we will need to compile it from source using apxs.

1. Install the required build tools and dependencies:
~~~
dnf install httpd-devel gcc make git -y
dnf install redhat-rpm-config -y
dnf install -y policycoreutils-python-utils
~~~
2. Download mod_evasive source:
~~~
cd /tmp
git clone https://github.com/jzdziarski/mod_evasive.git
~~~
3. Compile and install the Apache module:
~~~
cd mod_evasive
sed -i 's/remote_ip/client_ip/g' mod_evasive20.c
apxs -i -a -c mod_evasive20.c
~~~
4. Verify Apache can actually load it:
~~~
httpd -M | grep evasive
~~~
You want to see: `evasive20_module (shared)`

Then restart Apache:
~~~
systemctl restart httpd
~~~

5. Add the config:
~~~
mkdir -p /var/log/mod_evasive
chown apache:apache /var/log/mod_evasive
chmod 700 /var/log/mod_evasive
vi /etc/httpd/conf.d/mod_evasive.conf
~~~
Add the following configuration:
~~~
<IfModule evasive20_module>
DOSHashTableSize 3097
DOSPageCount 2
DOSSiteCount 50
DOSPageInterval 1
DOSSiteInterval 1
DOSBlockingPeriod 10
DOSLogDir "/var/log/mod_evasive"
</IfModule>
~~~
After installation, run:
~~~
apachectl configtest
~~~
You should see: `Syntax OK`

Next, Fix SELinux permissions so that apache can write to the /var/log/mod_evasive log file.
~~~
semanage fcontext -a -t httpd_sys_rw_content_t "/var/log/mod_evasive(/.*)?"
restorecon -Rv /var/log/mod_evasive
systemctl restart httpd
~~~

---
## Testing mod_evasive

Install perl:
~~~
dnf install -y perl
~~~

Since we compiled mod_evasive manually, the test script will NOT exist in /usr/share/doc like the lab expects. Instead, it is in the directory we cloned earlier: `/tmp/mod_evasive`
~~~
ls /tmp/mod_evasive
~~~
You should see `test.pl`

This test.pl script has an issue on some versions of Apache due to Carriage Return/New line syntax. To fix this issue, we need to change “\n\n” in the script to “\r\n\r\n” (Remember the backslashes)
~~~
vi test.pl
~~~
<img width="449" height="215" alt="Screen Shot 2026-03-11 at 7 54 08 PM" src="https://github.com/user-attachments/assets/3e598053-41d0-4baa-a063-2e9a7e18790e" />

Run the script: 
~~~
perl /tmp/mod_evasive/test.pl
~~~

---
## Logging

Rocky 9 uses systemd journaling, so run:
~~~
journalctl | grep -i evasive
~~~
There you should see a log file with something like:

<img width="622" height="41" alt="Screen Shot 2026-03-11 at 8 57 15 PM" src="https://github.com/user-attachments/assets/72a17ce4-c419-451b-9a53-1ae611f714c5" />

---
## Customizing mod_evasive

Change the DOSPageInterval from 1 second to 20 seconds:
~~~
vi /etc/httpd/conf.d/mod_evasive.conf
~~~
- Change DOSPageInterval from 1 > 20.
- Restart httpd
- From your kali workstation, refresh your page multiple times. You should receive a Forbidden (403) message after 2 reloads.

<img width="364" height="175" alt="Screen Shot 2026-03-11 at 9 05 58 PM" src="https://github.com/user-attachments/assets/26c2fb40-6f63-4ff7-a682-80fad1c6fb95" />

##

To finish the lab, review the DOSSiteCount parameter.  Make changes to the mod_evasive.conf file so that you can trigger a blacklist based on the SiteCounter settings.  
- `vi mod_evasive.conf`
- Change DOSSiteCount 50 > 3
- Change DOSBlockingPeriod 10 > 30
##
- DOSPageInterval 1 > 20 makes reloading the page more than twice in 20 seconds blacklist the IP.
- DOSSiteCount 50 > 3 makes the server block an IP after only 3 rapid requests instead of 50.
- DOSBlockingPeriod 10 > 30 to make the block on an IP last 30 seconds instead of 10.
