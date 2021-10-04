## Security

### OpenSSL 1.0.2zb

OpenSSL has been updated from 1.0.2za to 1.0.2zb to resolve issues with Let's Encrypt certificates.
cacerts

### cacerts

The cacerts bundle has been updated to the 2021-09-30 release which removes older expired root certificates and adds the following new root certificates:

* AC RAIZ FNMT-RCM SERVIDORES SEGUROS
* GlobalSign Root R46
* GlobalSign Root E46
* GLOBALTRUST 2020
* ANF Secure Server Root CA
* Certum EC-384 CA
* Certum Trusted Root CA

### nokogiri

The nokogiri gem has been updated to 1.12.5 to resolve CVE-2021-41098.