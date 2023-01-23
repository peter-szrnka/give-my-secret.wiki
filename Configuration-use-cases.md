# Introduction
On this page you can read a few use cases how Give My Secret can be configured and used. All keystore related steps are mandatory, these section titles will be marked with a "*".

## Create a Keystore for SSL*
A separate keystore is required to setup a secure, HTTPS based GMS instance.

TODO Continue

## Create a default keystore*
Default keystore is required to encrypt/decrypt some sensitive data stored in database, like the user's aliases and credentials.
TODO Continue

## Create a keystore folder*
You have to create a folder( ofc with the right permissions!) to store the keystores uploaded by your users. This folder will be passed to the Docker container as a property, so **no user data will be stored inside the GMS Docker container**.

# DB based authentication with PostgreSQL database + HTTPS protocol
TODO

# LDAP based authentication with MySQL database
TODO

