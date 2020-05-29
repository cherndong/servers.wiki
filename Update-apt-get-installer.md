Steps:

Difference between <apt-get update> and <apt-get upgrade>:
* apt-get update: update the version number of list of packages in the server so that Debian server knows if there are any newer packages need to be installed
* apt-get upgrade: unlike apt-get update, apt-get upgrade does the actual installation job.

Steps for apt-get update and installation:

1. Update apt-get package in Debian server using the following command:
   > sudo apt-get update

2. Upgrade apt-get package in Debian server using the following command:
   > sudo apt-get upgrade -y

3. Choose “instal the package maintainer’s version” if there is any upgrade message prompted.

