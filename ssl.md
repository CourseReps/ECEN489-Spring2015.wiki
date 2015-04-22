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
> openssl req -newkey rsa:2048 -keyout mykey.key -out mycert.csr
Country Name: US
State or Province (full name) Name: Texas
Locality Name (city): College Station
Organization Name: Texas A&M University
Organizational Unit Name: [$department]
Common Name: [$hostname].tamu.edu
Email Address []:
A challenge password []:
An optional company name []:
```
* Submit Request to [Certificate Service](https://cert.tamu.edu/request/)
* Obtain Approvals: InCommon will send email with link
* Get Certificate
  * Download site certificate ```X509 Base64 Certificate only``` as ```mycert.cer```
  * Download intermediate chain certificates ```X509 Base64 intermediates only``` as ```[$hostname]-incommon.cer```
  * Place key, site certificate, and intermediate chain certificate in secure location on server with proper owner and permissions.
