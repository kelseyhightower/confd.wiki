Before we begin be sure to [download and install confd](https://github.com/kelseyhightower/confd/wiki/Installation).

### Create the confdir

The confdir is where template resource configs and source templates are stored. The default confdir is `/etc/confd`. Create the confdir by executing the following command:

```Bash
sudo mkdir -p /etc/confd/{conf.d,templates}
```

You don't have to use the default confdir location. For example you can create the confdir under your home directory. Then you tell confd to use the new confdir via the `-confdir` flag.

```Bash
mkdir -p ~/confd/{conf.d,templates}
```