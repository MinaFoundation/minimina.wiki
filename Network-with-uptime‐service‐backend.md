We've included example network containing [uptime-service-backend](https://github.com/MinaFoundation/uptime-service-backend) in `tests/data/uptime_service_network`. This example includes incomplete configuration files for the `uptime_service_backend` and therefore the config files need to be filled with necessary data allowing the service to connect to AWS S3 bucket and Google Sheets.

The config files are placed here:
```bash
$ tree tests/data/uptime_service_network/uptime_service_config_test/
tests/data/uptime_service_network/uptime_service_config_test/
├── app_config.json
├── aws_creds.json
└── minasheets.json
```

Once config files are updated, change the name of the folder from `uptime_service_config_test` to `uptime_service_config`.

```bash
mv tests/data/uptime_service_network/uptime_service_config_test tests/data/uptime_service_network/uptime_service_config
```

Now you should be able to create and start the network:

```bash
# Create network
$ minimina network create \
  -n uptime \
  -t tests/data/uptime_service_network/topology.json \
  -g tests/data/uptime_service_network/genesis_ledger.json

# Start network
$ minimina network start -n uptime
```

### Network management

Managing this network is the same as in case of `default` or any other network from `topology`. For more details refer to:
 - [Default network](https://github.com/MinaFoundation/minimina/wiki/Default-network)
 - [Networks from topology](https://github.com/MinaFoundation/minimina/wiki/Networks-based-on-Lucy%E2%80%90generated-genesis-and-topology)