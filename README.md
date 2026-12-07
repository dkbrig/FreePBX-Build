Contains run book for FreePBX 17 and Asterisk 22 build

The install-sip-chilimac-cert.sh is a script that gets called after a new certificate is generated from Lets Encrypt.  It copies it into place on the Asterisk/FreePBX server and
restarts Asterisk with 'fwconsole restart'.  However, I have installed a self-signed certificate and no longer plan to use the LE certificate.  No reason to implement additional
moving parts by having an automated script when the 10 year expiring self-signed certificate will work fine.

The FreePBX-17-Asterisk-22-Consolidated-Runbook.md is the latest compiled from the other two runbooks in this repository.

An important note about this installation, it is all done manually, including installing MariaDB and building the databases manually.  That information is in the FreePBX_Asterisk_Database_addendum 
