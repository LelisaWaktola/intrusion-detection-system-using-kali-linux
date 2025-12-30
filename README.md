# intrusion-detection-system-using-kali-linux

sudo apt-get install snort -y // to install snort
cd /etc/snort
ls
nano snort.config
cd rules
nano rules
ls
nano local.rules
snort -T -c /etc/snort/snort.config   // to test the snort config 
snort -A console -c/etc/snort/snort.config     //to start snort
