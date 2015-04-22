# Secure Sockets Layer (SSL)

[Transport Layer Security](http://en.wikipedia.org/wiki/Transport_Layer_Security) (TLS) and its predecessor, [Secure Sockets Layer](http://en.wikipedia.org/wiki/Transport_Layer_Security) (SSL), are cryptographic protocols designed to provide secure data transfers over communication networks.
These protocols rely on certificates and hence asymmetric cryptography to authenticate the communicating entities.
A session key is subsequently employed to encrypt data flowing between the parties.
To implement these protocols, certificate authorities and a public key infrastructure are necessary to verify the relation between a certificate and its owner, as well as to generate, sign, and administer the validity of certificates.


## Texas A&M Certificate Service

[Texas A&M University](https://cert.tamu.edu/) has subscribed to the [InCommon Certificate Service](https://www.incommon.org/certificates/).
This service provides unlimited SSL certificates to domains owned by the university.


## Certificate Issuance Process

* Generate a Certificate Service Request (CSR)
```
> openssl req -newkey rsa:2048 -keyout {$hostname}.key -out {$hostname}.csr
Country Name: US
State or Province (full name) Name: Texas
Locality Name (city): College Station
Organization Name: Texas A&M University
Organizational Unit Name: {$department}
Common Name: {$hostname}.tamu.edu
Email Address []:
A challenge password []:
An optional company name []:
```
* Submit Request to [Certificate Service](https://cert.tamu.edu/request/)
* Obtain Approvals: InCommon will send email with link
* Get Certificate
  * Download site certificate ```X509 Base64 Certificate only``` as ```{$hostname}.cer```
  * Download intermediate chain certificate ```X509 Base64 intermediates only``` as ```{$hostname}-incommon.cer```

## Verify Certificate

Before proceeding, it may be useful to check key, certificate and verirify certificate chains.
```
openssl rsa -in {$hostname}.key -check
openssl x509 -in {$hostname}.cer -text -noout
openssl verify -verbose -CAfile {$hostname}-incommon.cer {$hostname}.cer
```
It may also be useful to make sure that MD5 hashes match. 
```
openssl rsa -noout -modulus -in {$hostname}.key | openssl md5
openssl x509 -noout -modulus -in {$hostname}.cer | openssl md5
```

## Apache HTTPD Configuration

Place key, site certificate, and intermediate chain certificate in secure location on server with proper owner and permissions.
After placing key, site certificate, and intermediate chain certificate on server; edit appropriate apache SSL configuration (```/etc/apache2```).
```
SSLEngine on
SSLCertificateFile /path/to/{$hostname}.cer
SSLCertificateKeyFile /path/to/{$hostname}.key
SSLCertificateChainFile /path/to/{$hostname}-incommon.cer
```

## [importing an existing x509 certificate and private key in Java keystore to use in ssl](http://stackoverflow.com/questions/906402/importing-an-existing-x509-certificate-and-private-key-in-java-keystore-to-use-i)