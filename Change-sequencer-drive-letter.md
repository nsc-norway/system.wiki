# Change the drive letter on the sequencer for the mounted data storage

This is a list of necessary changes to the LIMS integrations if changing the drive letter for the sequencing machine.

### 1. Script file

On the sequencer, in the folder `C:\gls\`, there are one or two scripts. Edit the drive letter in the line containing `DESTINATION_PATH`, near the top of the file.

    set DESTINATION_PATH=**?**:\gls_events