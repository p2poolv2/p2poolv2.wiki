During development we need to run multiple local nodes.

## Running Local Signet

The fastest way to get nodes up and running is to run the local
signet. This is how you do that:

### Build docker images

```
cd docker
docker compose build
```


### Run the script to start only the local signet bitcoind

```
cd docker
./run-p2pool.sh signet bitcoind
```

## Running P2Poolv2 Nodes

With local bitcoind running in signet mode you can run the p2poolv2
nodes.

### Run first node

The first node will be the bootstrap node that other nodes connect
to. It uses the `config.toml` file by default and uses port 6884.

```
just run
```

### Run second node

We specify the use of `config.1.toml` for this node. This will use
port 6885 and connect to the bootstrap node - as specified in the
config file.

```
just run config.1.toml
```

### Run third node

Use `config.2.toml`, runs on port 6886 and connects to bootstrap
node. This node will automatically discover the second node through
the bootstrap node and will make a direct connection to it.

```
just run config.2.toml
```

In the end all **three nodes are directly connected to each other** in
this setup.
