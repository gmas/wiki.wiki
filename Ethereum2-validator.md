Start geth 
```
docker run -d --name geth -p 30303:30303 -e 8545,8546 -v /data/goethereum/:/goethereum --network ethereum \
ethereum/client-go --goerli --http --http.addr "0.0.0.0" --datadir /goethereum --rpc
vhosts="*"
```

Start Prysm beacon
```
docker run d --name prysm-beacon -v /data/prysm/beacon:/opt/beacon -v /data/prysm/genesis.ssz:/opt/genesis.ssz --network ethereum \
gcr.io/prysmaticlabs/prysm/beacon-chain:stable --datadir=/opt/beacon --http-web3provider=http://geth:8545 \
--accept-terms-of-use --prater --genesis-state=/opt/genesis.ssz --rpc-host "0.0.0.0"
```

Start Prysm validator
```
docker run -d --name prysm-validator -v /data/prysm/validator:/opt/validator -v /data/prysm/passwd/password.txt:/opt/password.txt --network ethereum \
gcr.io/prysmaticlabs/prysm/validator --wallet-dir /opt/validator --datadir=/opt/validator --prater --accept-terms-of-use --wallet-password-file=/opt/password.txt --beacon-rpc-provider=prysm-beacon:4000
```
