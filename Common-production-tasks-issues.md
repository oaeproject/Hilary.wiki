# This page lists common production tasks/issues

## Issue: Group membership or content/discussion libraries are not up to date

User's libraries such as content, discussion and group memberships are created from denormalised data that is optimised for the various visibility permutation and to achieve high throughput. In very unlikely circumstances it's possible that these get out of sync.

For example, if a user cannot see the groups of which they are a member in their “My groups” list their memberships library has probably been corrupted.

This can be fixed by completely wiping the user's group memberships library. The next time the library is retrieved, it will be rebuilt on the fly.

Run the following in CQLSH:
```
delete from "LibraryIndex" where "bucketKey" = 'principals:memberships#u:OAE:foobar#public';
delete from "LibraryIndex" where "bucketKey" = 'principals:memberships#u:OAE:foobar#loggedin';
delete from "LibraryIndex" where "bucketKey" = 'principals:memberships#u:OAE:foobar#private';
```

## Change a tenancy to use a custom hostname

For example, the University of Fun has an OAE hostname uof.unity.ac but want to use unity.uof.ac. In these example commands unity.uof.ac is a placeholder for the tenancy's new hostname.

The client needs to update DNS for their new hostname like so;
```
unity.uof.ac CNAME b3f35dd8ae0a0414116b0f178b09cf9a.unity.ac
```

First generate an SSL key and CSR.
```
# cd /path/to/somewhere/safe/for/keys
# hostname=unity.uof.ac
# openssl genrsa -out ${hostname}.key 2048
# openssl req new -sha256 -key ${hostname}.key -out ${hostname}.csr
```

Send the CSR to the client, which they can use to buy an SSL certificate, which the client then sends to us.
This is often a zip file with both the certificate and any required intermediate certificates.
```
# cd /path/to/somewhere/safe/for/keys
# unzip 244306.zip
Archive:  244306.zip
  inflating: unity_uof_ac.crt    
  inflating: RootCertificates/IntermediateCertificate.crt  
  inflating: RootCertificates/RootCertificate.crt  
```
The root certificate is not required but the intermediates need to be added to the final certificate file.
```
# cat unity_uof_ac.crt RootCertificates/IntermediateCertificate.crt > server.crt
```
At this point we should make certain that the certificate is correct for the key as sometimes mistakes are made.
```
# (openssl x509 -in server.crt -noout -modulus | openssl md5 ; openssl rsa -in unity.uof.ac.key -noout -modulus | openssl md5) | uniq

```
<!---test above command--->

More details to come Monday...
