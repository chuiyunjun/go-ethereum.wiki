# Prepare
latest version:
- 1. node.js
- 2. npm
- 3. golang

# Setup
## 1. Build Geth from source
Clone this repository and enter the directory. (Make sure you are in the latest release branch)

Build Geth binary.
```shell
make all
```
put geth binary into the environment variable. Add the following line into ```*~/.bashrc``` file
```shell
export PATH=$PATH:~/go-ethereum/build/bin
```

Run this command in linux or restart the machine.  
```shell
source ~/.bashrc
```

## 2. Setup private chain
make a new directory and wrote a ```genesis.json``` file in that directory for creating the first block.

sample file: 
```json
{
 "nonce": "0x0000000000000042",
 "mixhash": "0x0000000000000000000000000000000000000000000000000000000000000000",
 "difficulty": "0x400",
 "alloc": {},
 "coinbase": "0x0000000000000000000000000000000000000000",
 "timestamp": "0x00",
 "parentHash": "0x0000000000000000000000000000000000000000000000000000000000000000",
 "extraData": "0x436861696e536b696c6c732047656e6573697320426c6f636b",
 "gasLimit": "0xffffffff",
 "config": {
    "chainId": 1004051250,
    "homesteadBlock": 0,
    "eip150Block": 0,
    "eip155Block": 0,
    "eip158Block": 0,
    "byzantiumBlock": 0,
    "constantinopleBlock": 0,
    "petersburgBlock": 0,
    "istanbulBlock": 0,
    "berlinBlock": 0,
    "ethash": {}
  }
}
```

Create a directory for miner1.
```
./
├── genesis.json
└── miner1/
```

Intialize the blockchain
```shell
geth --datadir miner1 init genesis.json
```

Create 2 accounts for testing
```shell 
geth --datadir miner1 account new
```
repeat it for the second account.

You will see 2 accounts now. Check by:
```shell
geth --datadir miner1 account list
```

Set the etherbase for accounts. Enter the js console of geth 
```
geth --datadir miner1 console
```
In the console:
```shell
> miner.setEtherbase(eth.accounts[1])
true
> eth.coinbase
"0xc6b5702b15a3794374e28f41f36e1e8dbdd564df"

```

Check the current balance of accounts:
```shell
> eth.getBalance(eth.accounts[0])
0
> eth.getBalance(eth.accounts[1])
0
```
Press Ctrl+d to exit the console

# 3. Mine
```shell
geth console --identity "miner1" --networkid 1004051250 --datadir miner1 --nodiscover --mine --http --http.port 8545 --port 30303 --http.api "eth,net,web3,admin,personal,miner" --miner.etherbase 0x4420429f87dc42023eddda17566faee2d8e18976 --allow-insecure-unlock --unlock 4420429f87dc42023eddda17566faee2d8e18976
```
- 1. ```identity```: you name it arbitrarily. 
- 2. ```networkid```: you name it, as long as it does not conflict with any one in https://chainlist.org/
- 3. ```datadir```: the data directory
- 4. ```nodiscover```: stop seeking for peers and avoid related logs generated periodically
- 5. ```mine```: enable mining
- 6. ```http```: after release 1.10, --rpc is removed.
- 7. ```http.port```: port of local http server. default is 8545
- 8. ```port```: default if 30303
- 9. ```http.api```: APIs are exposed. For contracts deployment use.
- 10. ```miner.etherbase```: set the etherbase of mining account
- 11. ```allow-insecure-unlock```: allow unlock account by specifying id in args:
- 12. ```unlock```: the id of the account to be unlocked; set accounts[0] here; check it by commands mentioned above.

After entering the console:
```
> miner.start(3)  # 3 is the thread number. you could customize it.
```
Then you will see the logs that keep being generated.

```
> miner.stop()
null
```

Check the balance after mining:
```
> eth.getBalance(eth.accounts[0])
280000000000000000000
```

Transfer currency unit from Wei to Eth
```
> web3.fromWei(eth.getBalance(eth.accounts[0]),'ether')
280
```

# 4. Send Transactions
```
> amount = web3.toWei(10,'ether')
"10000000000000000000"
> eth.sendTransaction({from:eth.accounts[0],to:eth.accounts[1],value:amount})
```
And you can check the balance now:
```
> web3.fromWei(eth.getBalance(eth.accounts[1]),'ether')
210
```
Currently the balance is unchanged.

Check the txpool status now:
```shell
> txpool.status
{
  pending: 1,
  queued: 0
}
```

Start Mining and you will see the balance/txpool.status change.



