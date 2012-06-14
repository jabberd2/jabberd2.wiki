udns package is not available in Debian Testing/Stable (due to security issue http://bugs.debian.org/cgi-bin/bugreport.cgi?bug=493599 ?)

Check its availability by the link http://packages.debian.org/search?keywords=udns&searchon=names&suite=all&section=all

Anyway, source DEB is available in Debian Sid so it is easy to build binary deb for any Debian distro
***
# Install build essentials
`sudo apt-get install devscripts fakeroot lintian patch wget`

# Prepare build folder
`mkdir ~/udns_build; cd ~/udns_build`

# Fetch UDNS source deb

## Option 1: Using apt-get
* Make sure /etc/apt/source.list contains deb-src line for Debian Sid
> deb-src http://ftp.de.debian.org/debian sid  main

* Update package list  
`apt-get update`

* Fetch Deb source package  
`apt-get source udns`

## Option 2: Manually using http://packages.debian.org/sid/libudns0

Grab tarball udns_x.y.z.orig.tar.gz  
`wget http://ftp.de.debian.org/debian/pool/main/u/udns/udns_0.0.9.orig.tar.gz`

Grab Debianization patch udns_0.0.9-3.diff.gz  
`wget http://ftp.de.debian.org/debian/pool/main/u/udns/udns_0.0.9-3.diff.gz` 

Unpack tarball  
`tar -xf udns_0.0.9.orig.tar.gz`

Apply debianization  
`zcat udns_0.0.9-3.diff.gz | patch -p1 -d udns-0.0.9`

**All in one line**  
`wget http://ftp.de.debian.org/debian/pool/main/u/udns/udns_0.0.9.orig.tar.gz &&
wget http://ftp.de.debian.org/debian/pool/main/u/udns/udns_0.0.9-3.diff.gz &&
tar -xf udns_0.0.9.orig.tar.gz &&
zcat udns_0.0.9-3.diff.gz | patch -p1 -d udns-0.0.9`

#Building
Go into udns source folder  
`cd udns-0.0.9`

Build package with debuild  
`dpkg-buildpackage  -rfakeroot -b -uc`

#Install UDNS debs
Fresh DEB files appears in parent forlder
`cd ~/udns_build; sudo  dpkg -i libudns0_*.deb libudns-dev_*.deb`


**All in on line**
`mkdir ~/udns_build && cd ~/udns_build && apt-get source udns && cd udns-0.0.9 && dpkg-buildpackage  -rfakeroot -b -uc && cd ~/udns_build && sudo  dpkg -i libudns0_*.deb libudns-dev_*.deb`