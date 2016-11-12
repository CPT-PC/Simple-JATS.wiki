
Before check why problems with 

```sh
## bug with ssh, check why need always
export LC_CTYPE=en_US.UTF-8
export LC_ALL=en_US.UTF-8

## start NGINX install:
# see https://www.digitalocean.com/community/tutorials/how-to-install-nginx-on-ubuntu-16-04

apt-get update
apt-get install nginx

# For firewall
# see https://www.digitalocean.com/community/tutorials/how-to-setup-a-firewall-with-ufw-on-an-ubuntu-and-debian-cloud-server
#  complemented by http://www.cyberciti.biz/faq/howto-configure-setup-firewall-with-ufw-on-ubuntu-linux/
```


`ufw app list` will return 
```
Available applications:
  Nginx Full
  Nginx HTTP
  Nginx HTTPS
  OpenSSH
# After `ufw allow 'Nginx HTTP'` will  return the same
  Nginx Full
  Nginx HTTP
  Nginx HTTPS
  OpenSSH
.. see also grep 'DEFAULT_' /etc/default/ufw
DEFAULT_INPUT_POLICY="DROP"
DEFAULT_OUTPUT_POLICY="ACCEPT"
DEFAULT_FORWARD_POLICY="DROP"
DEFAULT_APPLICATION_POLICY="SKIP"

... so 
ufw default allow outgoing  # outgoing policy changed to 'allow'
ufw default deny incoming  # incoming policy changed to 'deny'
ufw allow ssh
...
But lets stay
ufw status # Status: inactive
```


