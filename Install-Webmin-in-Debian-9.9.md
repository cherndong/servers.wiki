Webmin is unix based WHM (Web Hosting Management) tool. To help in your understanding, you can compare it to cPanel. However, cPanel is proprietary product, it comes with a cost. Webmin on the other hand is totally free.

We are going to run thru Webmin installation in this topic.

My server specification:
* T5 small processor, shared hosting provided by Alibaba cloud.
* 1 core CPU
* 1GB RAM
* Debian 9.9 linux operating system

Steps:

1. Login to server shell using sudoer enabled account

2. Run the following command to download webmin package:
   > sudo wget http://prdownloads.sourceforge.net/webadmin/webmin_1.941_all.deb

3. Prior to the actual installation, run the following command to make sure that all dependent packages are installed:
   > sudo apt-get install perl libnet-ssleay-perl openssl libauthen-pam-perl libpam-runtime libio-pty-perl apt-show-versions python

4. Run the following command to install the Webmin package that we have just downloaded:
   > sudo dpkg --install webmin_1.941_all.deb

5. You should see a new URL with port 10000 provided by the installer after a successful Webmin installation. Paste the URL into your browser to navigate to Webmin.

6. Use the linux account you used for Webmin installation to login to Webmin admin page.

7. If you have installed firewall in your server before, make sure to allow inbound traffic via port 10000.

Reference:
* http://www.webmin.com/deb.html