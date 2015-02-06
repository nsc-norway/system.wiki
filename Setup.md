Configuration changes to pure UiO-based servers.

## Root email
Set the root email to an appropriate list. For LIMS servers use the LIMS IT list:

    echo "clarity-lims-it@sequencing.uio.no" > /etc/uio/conf/root-mail

To see that it worked, give CFEngine some time to do its thing (5 min), then look in `/etc/postfix/virtual_alias_maps` and see that the address is present. 

## Backup
See [Backups](Backups)