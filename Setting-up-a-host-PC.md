# Setup a new host PC
## Windows
We assume that we start with a fresh installation of Windows 10/11 without any installed programs. 

0. Clone or download the repository
1. Install Python [3.10](https://www.python.org/ftp/python/3.10.0/python-3.10.0-amd64.exe) or [3.11](https://www.python.org/ftp/python/3.11.9/python-3.11.9-amd64.exe)
2. Download and install NodeJS from [here](https://nodejs.org/en/download/prebuilt-installer)
3. Navigate to `Software/host/RobotManager`
4. Run the `install.py` script using Python 3.10 or 3.11
5. Open up port 6666 for TCP connections in the Windows Firewall.
*  Open up "Firewall and network protection" in the Windows menu
*  Open "Advanced Settings"
*  Go to "Inbound Rules", right-click "New Rule.
*  In the "Rule Type" select "Port"
*  Select "TCP" and enter port "6666"
*  Set "Allow the connection"
*  Give any name and click "Finish"
*  Repeat for "Outbound Rules"

**Attention**: If additional Firewalls are installed, please make sure to open up the TCP ports as well, otherwise it could lead to connection issues.

## MacOS

## Linux



# Run the Host Program
1. Navigate to `Software/host/RobotManager`
2. run `python ./main.py`
3. (optional): connect bluetooth gamepads before or during running the host program