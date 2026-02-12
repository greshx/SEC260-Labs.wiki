## Overview - PKI CA Certification diagram:

<img width="832" height="630" alt="Screen Shot 2026-02-10 at 3 48 10 PM" src="https://github.com/user-attachments/assets/f5949d63-ddd4-4622-8e7e-f908dab07e1b" />

---

#### Goal: Configure a Private Certificate Authority using OpenSSL, request a certificate from a separate web server, and use the CA to issue/sign the certificate.

#### Overview: Create keys, make ca-miller (henceforth reffered to as host 2) a CA, create CSR on apache web server (henceforth referred to as host 1), scp CSR to CA, CA signs cert, scp issued cert back to web server into /root/, then cat files as final output.

---
## Initial Setup

- Make sure network adapter is connected on host 2, your new rocky VM (ca-miller).
- Test connectivity, make sure sshd service is running, allow port 22 on the firewall, install OpenSSL, and change system hostname:
~~~
sudo -i
ip a (IP: 10.0.17.52 /24)
ping -c 3 google.com
systemctl status sshd
firewall-cmd --permanent --add-port=22/tcp
firewall-cmd --reload
dnf install -y openssl
nmtui
~~~

<img width="351" height="209" alt="Screen Shot 2026-02-10 at 2 59 43 PM" src="https://github.com/user-attachments/assets/958f515d-8df0-407f-a844-0b7406c61846" />

- We also need to install openssl on host_1, (apache web server):
~~~
sudo -i
dnf install -y openssl
~~~

---

## Create the Web Server private key + CSR (Host 1)

- Generate a password-protected private key:
~~~
cd /root
openssl genrsa -aes256 -out websrv.key 2048
~~~
- Create a CSR (Certificate Signing Request):
~~~
openssl req -new -key websrv.key -out websrv.csr
~~~
- When prompted for subject fields, make these match exactly:
  - Organization Name (O): Joyce310
  - Organizational Unit Name (OU): Joyce310
  - Common Name (CN): Joyce310
  - (Leave other fields - Country/State/City/Email/Password/Company - blank)
- Verify CSR contents:
~~~
openssl req -in websrv.csr -noout -text | head -n 40
~~~

---

## Create the Certificate Authority (Host 2):

- Build a simple CA directory structure and generate the ca private key:
~~~
sudo -i
mkdir -p /root/ca
cd /root/ca
openssl genrsa -out cakey.pem 4096
~~~
- Create a self-signed CA certificate (cacert.pem):
~~~
openssl req -x509 -new -nodes -key cakey.pem -sha256 -days 3650 -out cacert.pem
~~~
- When prompted, set:
  - Organization Name (O): Joyce310
  - Organizational Unit Name (OU): Joyce310
  - Common Name (CN): Joyce310
  - (Leave other fields - Country/State/City/Email - blank)

---

## Securely transfer the CSR from Web Server → CA

- First, make sure to set the root password on host 2 (CA), and then allow ssh root login:
~~~
sudo passwd root
sudo vi /etc/ssh/sshd_config
~~~
- Find the line that says PermitRootLogin, uncomment it and change it to: `PermitRootLogin Yes`
~~~
sudo systemctl restart sshd
~~~
- On Host_1 (Web Server), copy CSR to CA using scp:
~~~
scp /root/websrv.csr root@CA_IP:/root/ca/
(In my case, IP is 10.0.15.52)
~~~

---

## CA signs the Web Server certificate (Host 2):

~~~
cd /root/ca
openssl x509 -req -in websrv.csr -CA cacert.pem -CAkey cakey.pem -CAcreateserial -out websrv.crt -days 825 -sha256
~~~
- Verify:
~~~
openssl x509 -in /root/ca/websrv.crt -noout -subject -issuer -dates
~~~

---

## Securely copy the issued cert from CA → Web Server:

- First, make sure to set the root password on host 1 (Web Server), and then allow ssh root login:
~~~
sudo passwd root
sudo vi /etc/ssh/sshd_config
~~~
- Find the line that says PermitRootLogin, uncomment it and change it to: `PermitRootLogin Yes`
~~~
sudo systemctl restart sshd
~~~
- On Host 2 (CA), copy cert back to Web Server:
~~~
scp /root/ca/websrv.crt root@WEB_IP:/root/
(In my case, IP is 10.0.17.15)
~~~

---

## Final output:

- Test that all the proper files have been created by catting them out:
- Host 2 (CA):
~~~
cat /root/ca/cacert.pem
~~~
- Host 1 (Web server):
~~~
cat /root/websrv.key
cat /root/websrv.crt
~~~
