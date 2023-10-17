### Networks based on Lucy-generated genesis and topology

We also provide two example networks in `./tests/data/`, `small_network` and `large_network`, with all required keys and files. To create and deploy these networks

```bash
# create large-network's docker compose file
minimina network create \
  -g ./tests/data/large_network/genesis_ledger.json \
  -t ./tests/data/large_network/topology.json \
  -n large-network

# start large-network
minimina network start -n large-network

# stop large-network
minimina network stop -n large-network

# delete large-network
minimina network delete -n large-network
```

```bash
# create small-network's docker compose file
minimina network create \
  -g ./tests/data/small_network/genesis_ledger.json \
  -t ./tests/data/small_network/topology.json \
  -n small-network

# start small-network
minimina network start -n small-network

# stop small-network
minimina network stop -n small-network

# delete small-network
minimina network delete -n small-network
```