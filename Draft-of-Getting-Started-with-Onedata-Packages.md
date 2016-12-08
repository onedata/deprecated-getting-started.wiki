# Onedata installation using Linux Packages

## Supported Operation Systems

- Ubuntu 16.04

## Requirements

Command `hostname -f`must return a FQDM.

In order to configure that one needs to setup this in a DNS (hard way), edit /etc/hosts so that one of the lines looked like:
~~~
<the ip of your machine or 172.0.0.1>    <hostname>.<some domain name>    <hostname>
~~~
where `<hostname>.<some domain name>` forms a proper FQDN.

WITHOUT THAT ONEDATA COMPONENTS WILL FAIL TO INSTALL

## Onezone
### Installation
~~~
curl -sS  http://get.onedata.org/onezone.sh | bash
or
wget -q -O - http://get.onedata.org/onezone.sh | bash
~~~
### Configuration

### Starting and Stoping

### Debugging 


wget -q -O - http://get.onedata.org/oneclient.sh | bash    # for oneclient
wget -q -O - http://get.onedata.org/oneprovider.sh | bash  # for oneprovider

curl -sS  http://get.onedata.org/oneclient.sh | bash       # for oneclient
curl -sS  http://get.onedata.org/oneprovider.sh | bash     # for oneprovider