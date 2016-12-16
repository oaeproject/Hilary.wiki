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

For example University of Fun has hostname uof.unity.ac but want to use unity.uof.ac.

First generate an SSL key and CSR.

Send the CSR to the client, which they can use to buy an SSL certificate, which the client then sends to us.

The client also needs to update DNS for their new hostname like so;
```
  unity.uof.ac CNAME b3f35dd8ae0a0414116b0f178b09cf9a.unity.ac
```
more details to come shortly...
