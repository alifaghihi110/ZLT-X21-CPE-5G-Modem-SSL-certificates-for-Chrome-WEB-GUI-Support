# ZLT-X21-CPE-5G-Modem-SSL-certificates-for-Chrome-WEB-GUI-Support
in ZLT X21 with  Chrome Browser Cannot Login https://192.168.1.1 Scrip for Solution run in Terminal ADB Shell


# Problem
ZLT-X21 is running mini_httpd on port 443 using /etc/mini_httpd.pem, which currently fails modern Chrome checks for three reasons:

Weak signature & key: It uses sha1WithRSAEncryption and a 1024-bit RSA key (Chrome rejects SHA-1 and keys smaller than 2048 bits).

Missing SAN: It has no subjectAltName (IP:192.168.1.1) extension, which Chrome requires instead of relying solely on CN.

Read-only root filesystem: / (ubi0:system) is mounted read-only (ro), while /tmp and /mnt/userdata are writable (rw).


# Copy And Paste in Terminal (sh-4.4#)

```
cat <<'EOF' > /tmp/renew_zlt_ssl.sh
#!/bin/sh
set -e

IP="${1:-}"
if [ -z "$IP" ]; then
  IP=$(ip route 2>/dev/null | awk '/default/ {print $3; exit}')
fi
if [ -z "$IP" ]; then
  IP=$(ifconfig 2>/dev/null | awk '/inet addr:/ && $2 !~ /127\.0\.0\.1/ {sub(/addr:/,"",$2); print $2; exit}')
fi
[ -z "$IP" ] && IP="192.168.1.1"

echo "[*] Target IP / SAN: $IP"

cat <<CNFE > /tmp/openssl_san.cnf
[req]
default_bits = 2048
prompt = no
default_md = sha256
distinguished_name = dn
x509_extensions = v3_req

[dn]
CN = $IP

[v3_req]
subjectAltName = IP:$IP
basicConstraints = CA:FALSE
keyUsage = digitalSignature, keyEncipherment
extendedKeyUsage = serverAuth
CNFE

openssl req -x509 -nodes -newkey rsa:2048 -days 825 \
  -keyout /tmp/server.key \
  -out /tmp/server.crt \
  -config /tmp/openssl_san.cnf 2>/dev/null

cat /tmp/server.key /tmp/server.crt > /tmp/mini_httpd_new.pem
chmod 600 /tmp/mini_httpd_new.pem

if [ -f /tmp/mini_httpd_s.conf ]; then
  sed -i 's|^certfile=.*|certfile=/tmp/mini_httpd_new.pem|' /tmp/mini_httpd_s.conf
  killall -9 mini_httpd 2>/dev/null || true
  sleep 1
  rm -f /tmp/mini_httpd_s.pid
  /usr/bin/mini_httpd -C /tmp/mini_httpd_s.conf >>/tmp/mini_httpd_s.log 2>&1
  sleep 1
  ps | grep mini_httpd | grep -v grep || true
elif command -v uhttpd >/dev/null 2>&1 && [ -f /etc/config/uhttpd ]; then
  cp /tmp/server.crt /etc/uhttpd.crt 2>/dev/null || true
  cp /tmp/server.key /etc/uhttpd.key 2>/dev/null || true
  /etc/init.d/uhttpd restart 2>/dev/null || true
elif command -v nginx >/dev/null 2>&1; then
  nginx -s reload 2>/dev/null || true
else
  echo "[!] No known config auto-updated. Certificate ready at /tmp/server.crt and /tmp/mini_httpd_new.pem"
fi

echo ""
echo "[*] Live TLS check on $IP:443:"
openssl s_client -connect "$IP:443" </dev/null 2>/dev/null | \
  openssl x509 -noout -dates -subject -text 2>/dev/null | \
  grep -E "Not Before|Not After|Subject:|Signature Algorithm|IP Address" || true

echo ""
echo "[*] Copy this /tmp/server.crt into your PC/Mac Trusted Root store:"
cat /tmp/server.crt
EOF
chmod +x /tmp/renew_zlt_ssl.sh
/tmp/renew_zlt_ssl.sh

```

# Now Test IN Chrome With https://192.168.1.1


# How to Apply & Verify

1.Run the Script on the ZLT X21

Check detected IP & server.Run /tmp/renew_zlt_ssl.sh (or /tmp/renew_zlt_ssl.sh 192.168.0.1 if your ZLT X21 login IP is different).Verification: The output prints Signature Algorithm: 
sha256WithRSAEncryption, your IP under IP Address:, and the -----BEGIN CERTIFICATE----- block.

2.Trust server.crt in Chrome and Restart

Avoid browser warnings.Save the printed -----BEGIN CERTIFICATE----- ... -----END CERTIFICATE----- block as server.crt on your computer, import it into Trusted Root Certification Authorities (certmgr.msc on Windows or Keychain Access -> Always Trust on macOS), and run chrome://restart.Verification: Opening https://<your-zlt-ip> in Chrome loads the web UI without a certificate or SAN warning.
