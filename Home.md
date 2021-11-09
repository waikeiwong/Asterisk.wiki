# Asterisk Installation Tutorial

How to install Asterisk step by step.

# Instructions

Step 1: Root User
Run the command on the terminal and insert the root password.

`su`

Step 2: Update the System

`yum -y update`

Step 3: Install dependence

`yum -y install nano wget`

Step 4: Disable SELinux

To disable SELinux edit file /etc/selinux/config and change policy from enforcing to disabled.

`nano /etc/selinux/config`

To check the status of SELinux

`setenforce 0`

`sestatus`

Step 3: Download the source code

`cd /usr/src
`wget http://downloads.asterisk.org/pub/telephony/asterisk/asterisk-16-current.tar.gz`

`tar -xzvf asterisk-18-current.tar.gz`

`rm -rf asterisk-18-current.tar.gz`

`cd asterisk-*/`

`yum -y install epel-release`

`dnf --enablerepo=powertools install libedit-devel`

`contrib/scripts/install_prereq install`

`./configure –libdir=/usr/lib64 –with-pjproject-bundled –with-jansson-bundled`

`make menuselect`

`make`

`make install`

`make samples`

`mkdir /etc/asterisk/samples`

`mv /etc/asterisk/*.* /etc/asterisk/samples/`

`make basic-pbx`

Start Asterisk

`systemctl start asterisk`

`systemctl status asterisk`

`cd /etc/asterisk`

`ls`

Run Asterisk on Console

`asterisk -r`



