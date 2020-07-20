### Extract a private key from a PKCS12 key store
openssl pkcs12 -nocerts -out user01.key -in user01.p12

### Extract an x509 cert from a PKCS12 key store
openssl pkcs12 -clcerts -nokeys -nodes -out user01.pub -in user01.p12

### Extract public key from x509 certificate
openssl x509 -in user01.pem -pubkey -noout > user01.pub