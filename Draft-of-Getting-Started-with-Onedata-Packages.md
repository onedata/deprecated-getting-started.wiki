# Onedata installation using Linux Packages

## Supported Operation Systems

- Ubuntu 16.04

## Requirements

Command `hostname -f`must return a proper [FQDN](https://en.wikipedia.org/wiki/Fully_qualified_domain_name).

In order to configure that one needs to setup this in a DNS (hard way), edit /etc/hosts so that one of the lines looked like:
~~~
<ip of your machine or 172.0.0.1>    <hostname>.<some domain name>    <hostname>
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

Oneprovider and Onezone are cluster solutions, service that is started upon the installation is called OnePanel - and its purpose is to setup those clusters.

In order to configure Onezone using OnePanel we supply it with a configuration *yaml* file. Example configuration:

export ONEPANEL_BATCH_MODE=true
export ONEZONE_CONFIG=$(cat /tmp/onezone.yml)
sudo -E python /tmp/onezone.py

~~~
cluster:
  domainName: "a.b"
  autoDeploy: true
  nodes:
    n1:
      hostname: "localhost"
  managers:
    mainNode: "n1"
    nodes:
      - "n1"
  workers:
    nodes:
      - "n1"
  databases:
    nodes:
      - "n1"
onezone:
  name: "Example Zone"
  domainName: "localhost.a.b"
onepanel:
  users:
    "admin":
      password: "password"
      userRole: "admin"
    "user":
      password: "password"
      userRole: "regular"
~~~



### Starting and Stoping


### Removing
~~~
sudo systemctl daemon-reload
sudo systemctl stop couchbase-server 
sudo systemctl stop onezone
sudo systemctl stop oz-worker
sudo systemctl stop oz-panel
sudo systemctl stop cluster-manager
sudo systemctl daemon-reload 
sudo rm -rf /var/lib/oz_panel
sudo rm -rf /usr/lib/oz_panel
sudo rm -rf /usr/lib/oz_worker
sudo rm -rf /var/lib/oz_worker
sudo rm -rf /usr/lib/cluster_manager/
sudo rm -rf /tmp/oz_panel
sudo rm -rf /tmp/oz_worker
sudo rm -rf /tmp/onedata
sudo rm -rf /tmp/onedata
sudo rm -rf /tmp/onedata
sudo rm -rf /tmp/cluster_manager
sudo rm -rf /var/lib/cluster_manager
sudo rm -rf /opt/couchbase/
sudo apt purge cluster-manager onezone oz-worker oz-panel couchbase-server-community
sudo systemctl reload oz_worker oz_panel couchbase-server cluster-manager
~~~
### Debugging 


wget -q -O - http://get.onedata.org/oneclient.sh | bash    # for oneclient
wget -q -O - http://get.onedata.org/oneprovider.sh | bash  # for oneprovider

curl -sS  http://get.onedata.org/oneclient.sh | bash       # for oneclient
curl -sS  http://get.onedata.org/oneprovider.sh | bash     # for oneprovider

