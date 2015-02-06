The VM-based LIMS servers are backed up by the central UiO system.

* cees-lims.sequencing.uio.no
* sandbox-lims.sequencing.uio.no

## File-based backup
All of `/opt/gls/clarity` is added to the backup. 

To confirm that something is backed up, run this command:
    sudo dsmc q backup -subdir=yes /opt/gls/clarity/

(can also remove -subdir=yes to not show the entire tree)


## Database backup
Direct backups of the database in `/var/lib/pgsql` is disabled. These will be inconsistent anyway, because the backup tool doesn't take all files at exactly the same time.

