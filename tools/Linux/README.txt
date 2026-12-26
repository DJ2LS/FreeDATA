Suggested instructions for using the install and run scripts.

Before running the install script, ensure that your account is in the
"dialout" group, and that your account has "sudo" privileges.  Refer to 
your particular OS variant for instructions on how to do this.

To install the FreeDATA software:

Open a terminal shell and run the following commands:

mkdir ~/freedata

cd ~/freedata

wget https://raw.githubusercontent.com/DJ2LS/FreeDATA/main/tools/Linux/install-freedata-linux.sh

wget https://raw.githubusercontent.com/DJ2LS/FreeDATA/main/tools/Linux/run-freedata-linux.sh

To install from the main FreeDATA branch, run:
bash install-freedata-linux.sh

or to install from the develop FreeDATA branch, run:
bash install-freedata-linux.sh develop

Note: The install script builds Codec2 from source and is locked to version
1.3.0, the final legacy release.  Codec2 2.0.0 and later remove the legacy
FreeDV modes and no longer build the HF data modes that FreeDATA needs by
default, so newer versions are not compatible with this script.  Please do not
change the "codec2ver" setting in the install script.


To run the FreeDATA software:

Open a terminal shell and run the following commands:

cd ~/freedata

bash run-freedata-linux.sh


To view debugging output while running FreeDATA:

Open a terminal shell.

cd ~/freedata

To view the GUI debug output:
tail -f FreeDATA-client.log

To view the server debug output:
tail -f FreeDATA-server.log


The run script looks for the config.ini file at: 
$HOME/.config/FreeDATA/config.ini

If it isn't found, we place a copy of config.ini.example into that location
to give FreeDATA something to start with.  Changes to the defaults can be
made within the FreeDATA GUI.
