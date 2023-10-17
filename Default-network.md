### Default network

Create a network with default settings called `default`

```bash
minimina network create
```

Investigate the network directory `~/.minimina/default/`

```bash
$ tree -p ~/.minimina/default/

~/.minimina/default/
├── [-rw-rw-r--]  create_schema.sql
├── [-rw-rw-r--]  docker-compose.yaml
├── [-rw-rw-r--]  genesis_ledger.json
├── [drwx------]  libp2p-keypairs
│   ├── [-rw-------]  mina-archive
│   ├── [-rw-r--r--]  mina-archive.peerid
│   ├── [-rw-------]  mina-bp-1
│   ├── [-rw-r--r--]  mina-bp-1.peerid
│   ├── [-rw-------]  mina-bp-2
│   ├── [-rw-r--r--]  mina-bp-2.peerid
│   ├── [-rw-------]  mina-seed-1
│   ├── [-rw-r--r--]  mina-seed-1.peerid
│   ├── [-rw-------]  mina-snark-coordinator
│   ├── [-rw-r--r--]  mina-snark-coordinator.peerid
│   ├── [-rw-------]  mina-snark-worker-1
│   └── [-rw-r--r--]  mina-snark-worker-1.peerid
├── [-rw-rw-r--]  network.json
├── [drwx------]  network-keypairs
│   ├── [-rw-------]  mina-archive
│   ├── [-rw-r--r--]  mina-archive.pub
│   ├── [-rw-------]  mina-bp-1
│   ├── [-rw-r--r--]  mina-bp-1.pub
│   ├── [-rw-------]  mina-bp-2
│   ├── [-rw-r--r--]  mina-bp-2.pub
│   ├── [-rw-------]  mina-seed-1
│   ├── [-rw-r--r--]  mina-seed-1.pub
│   ├── [-rw-------]  mina-snark-coordinator
│   ├── [-rw-r--r--]  mina-snark-coordinator.pub
│   ├── [-rw-------]  mina-snark-worker-1
│   └── [-rw-r--r--]  mina-snark-worker-1.pub
├── [-rw-rw-r--]  replayer_input.json
├── [-rw-rw-r--]  services.json
└── [-rw-rw-r--]  zkapp_tables.sql
```
**Note:** By default, minimina saves files in `$HOME\.minimina`. To customize this location, set the `$MINIMINA_HOME` environment variable, and files will be stored in `$MINIMINA_HOME\.minimina`.

The default network can be started, stopped, and deleted

```bash
minimina network start
minimina network stop
minimina network delete
```

Default network info and status can be queried

```bash
minimina network info
minimina network status
```