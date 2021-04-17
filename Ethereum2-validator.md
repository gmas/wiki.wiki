Start geth 
```
docker run -d --name geth -p 30303:30303 -e 8545,8546 -v /data/goethereum/:/goethereum --network ethereum \
ethereum/client-go --goerli --http --http.addr "0.0.0.0" --datadir /goethereum --rpc
vhosts="*"
```

Start Prysm beacon
```
docker run -d --name prysm-beacon -v /data/prysm/beacon:/opt/beacon -v /data/prysm/genesis.ssz:/opt/genesis.ssz \
-p 13000:13000 -p 12000:12000/udp -e 8080 --network ethereum \
gcr.io/prysmaticlabs/prysm/beacon-chain:stable --datadir=/opt/beacon --http-web3provider=http://geth:8545 --accept-terms-of-use --prater --genesis-state=/opt/genesis.ssz --rpc-host "0.0.0.0" --monitoring-host "0.0.0.0"^
```

Import keys
```
docker run --rm -it -v /data/prysm/validator:/opt/validator -v /root/eth2deposit-cli-256ea21-linux-amd64/validator_keys:/opt/validator_keys \
gcr.io/prysmaticlabs/prysm/validator -- accounts import --keys-dir=/opt/validator_keys --prater --wallet-dir /opt/validator --accept-terms-of-use
```

Start Prysm validator
```
docker run --name prysm-validator -d --network ethereum -v /data/prysm/validator:/opt/validator -v /data/prysm/passwd/password.txt:/opt/password.txt -e 8081 gcr.io/prysmaticlabs/prysm/validator --wallet-dir /opt/validator --datadir=/opt/validator --prater --accept-terms-of-use --wallet-password-file=/opt/password.txt --beacon-rpc-provider=prysm-beacon:4000 --monitoring-host "0.0.0.0"
```

Start Prometheus
```
docker run -d --name prometheus --network ethereum -e 9090 -v /data/prometheus:/etc/prometheus prom/prometheus
```

Start Grafana
```
docker run -d -p 127.0.0.1:3000:3000 --name grafana --network ethereum grafana/grafana
```