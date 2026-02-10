## Overview - PKI CA Certification diagram:

<img width="832" height="630" alt="Screen Shot 2026-02-10 at 3 48 10 PM" src="https://github.com/user-attachments/assets/f5949d63-ddd4-4622-8e7e-f908dab07e1b" />

---

Goal: Configure a Private Certificate Authority using OpenSSL, request a certificate from a separate web server, and use the CA to issue/sign the certificate

---
## Initial Setup

- Make sure network adapter is connected on your new web server.
- Test connectivity, make sure sshd service is running, allow port 22 on the firewall, and change system hostname:
~~~
ip a (IP: 10.0.17.52 /24)
ping -c 3 google.com
systemctl status sshd
sudo firewall-cmd --permanent --add-port=22/tcp
sudo firewall-cmd --reload
sudo nmtui
~~~

<img width="351" height="209" alt="Screen Shot 2026-02-10 at 2 59 43 PM" src="https://github.com/user-attachments/assets/958f515d-8df0-407f-a844-0b7406c61846" />

## Procedure