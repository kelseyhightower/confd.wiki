By default confd will try and connect to etcd at `http://127.0.0.1:4001`. To connect to a different set of etcd node you can use the `-node` flag on the command line:

```Bash
confd -node http://etcd0.example.com:4001 -node http://etcd1.example.com:4001
```

Or via the `etcd_nodes` configuration option in the confd configuration file, i.e. `/etc/confd/confd.toml`.

```TOML
etcd_nodes = [
  "http://etcd0.example.com:4001",
  "http://etcd1.example.com:4001",
]
```