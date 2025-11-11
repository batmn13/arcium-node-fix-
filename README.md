# arcium-node-fix-
this fixes arcium node issues 


```
nano node-config.toml
```

```
[node]
rpc_url = "https://api.devnet.solana.com"

identity_keypair = "/usr/arx-node/node-keys/node_identity.pem"
operator_keypair = "/usr/arx-node/node-keys/node_keypair.json"
callback_keypair = "/usr/arx-node/node-keys/callback_keypair.json"

listen_address = "0.0.0.0:8000"
advertise_address = "<YOUR_PUBLIC_IP>:8000"
```

save it by CTRL+O OR ENTER OR CTRL+X

```
nano run.sh
```

```
#!/usr/bin/env bash
set -euo pipefail

docker rm -f arx-node 2>/dev/null || true
mkdir -p arx-node-logs
chmod 600 identity.pem || true

docker run -d --name arx-node --restart unless-stopped \
  -v "$PWD/node-config.toml:/usr/arx-node/node_config.toml" \
  -v "$PWD/node-keypair.json:/usr/arx-node/node-keys/node_keypair.json" \
  -v "$PWD/callback-kp.json:/usr/arx-node/node-keys/callback_keypair.json" \
  -v "$PWD/identity.pem:/usr/arx-node/node-keys/node_identity.pem" \
  -v "$PWD/arx-node-logs:/usr/arx-node/logs" \
  -p 8000:8000 \
  arcium/arx-node
```

save it too 
CTRL+O OR ENTER OR CTRL+X

```
chmod +x run.sh
./run.sh
```

## to check logs

```
docker logs -f arx-node
```

