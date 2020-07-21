```
# Download the certificate
openssl s_client -showcerts -connect example.com:443 </dev/null 2>/dev/null | openssl x509 -outform PEM > example_com.crt

sudo cp example_com.crt /etc/pki/ca-trust/source/example_com.crt
sudo update-ca-trust enable
sudo update-ca-trust extract
```