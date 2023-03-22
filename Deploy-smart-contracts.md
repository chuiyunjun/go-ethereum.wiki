# 1. Prepare
latest version
- 1. node.js
- 2. npm
- 3. golang

# 2. Install
```shell
npm install -g truffle
npm install -g sloc
```

# 3. Deploy a sample contract
## 3.1 Download an example contract

```shell
truffle unbox metacoin [PATH/TO/DIRECTORY]
```

## 3.2 Deploy
You will see the directory structure is like:
```
./
├── contracts/
├── migrations/
├── test/
└── truffle-config.js
```

- 1. ```contracts/```: Directory for [Solidity contracts](https://trufflesuite.com/docs/truffle/getting-started/interacting-with-your-contracts)
- 2. ```migrations/```: Directory for [scriptable deployment files](https://trufflesuite.com/docs/truffle/getting-started/running-migrations#migration-files)
- 3. ```test/```: Directory for test files for [testing your application and contracts](https://trufflesuite.com/docs/truffle/testing/testing-your-contracts)
- 4. ```truffle.js```: Truffle [configuration file](https://trufflesuite.com/docs/truffle/reference/configuration)

modify ```truffle-config.js``` file to make it compatible with the private blockchain as follow:
```
/**
 * Use this file to configure your truffle project. It's seeded with some
 * common settings for different networks and features like migrations,
 * compilation and testing. Uncomment the ones you need or modify
 * them to suit your project as necessary.
 *
 * More information about configuration can be found at:
 *
 * https://trufflesuite.com/docs/truffle/reference/configuration
 *
 * To deploy via Infura you'll need a wallet provider (like @truffle/hdwallet-provider)
 * to sign your transactions before they're sent to a remote public node. Infura accounts
 * are available for free at: infura.io/register.
 *
 * You'll also need a mnemonic - the twelve word phrase the wallet uses to generate
 * public/private key pairs. If you're publishing your code to GitHub make sure you load this
 * phrase from a file you've .gitignored so it doesn't accidentally become public.
 *
 */

// require('dotenv').config();
// const mnemonic = process.env["MNEMONIC"];
// const infuraProjectId = process.env["INFURA_PROJECT_ID"];

// const HDWalletProvider = require('@truffle/hdwallet-provider');

module.exports = {
  /**
   * Networks define how you connect to your ethereum client and let you set the
   * defaults web3 uses to send transactions. If you don't specify one truffle
   * will spin up a development blockchain for you on port 9545 when you
   * run `develop` or `test`. You can ask a truffle command to use a specific
   * network from the command line, e.g
   *
   * $ truffle test --network <network-name>
   */

  networks: {
    // Useful for testing. The `development` name is special - truffle uses it by default
    // if it's defined here and no other network is specified at the command line.
    // You should run a client (like ganache, geth, or parity) in a separate terminal
    // tab if you use this network and you must also set the `host`, `port` and `network_id`
    // options below to some value.
    //
    development: {
     host: "127.0.0.1",     // Localhost (default: none)
     port: 8545,            // Standard Ethereum port (default: none)
     network_id: "*",       // Any network (default: none)
     chainID: 1004051250    // your id in genesis.json
    }
    //
    // goerli: {
    //   provider: () => new HDWalletProvider(mnemonic, `https://goerli.infura.io/v3/${infuraProjectId}`),
    //   network_id: 5,       // Goerli's id
    //   chain_id: 5
    // }
  },

  // Set default mocha options here, use special reporters etc.
  mocha: {
    // timeout: 100000
  },

  // Configure your compilers
  compilers: {
    solc: {
      version: "0.8.13",      // Fetch exact version from solc-bin
    }
  }
};
```

First, open another terminal tab to starting mining on private eth blockchain.

compile 
```shell
truffle compile
```

deploy
```
truffle migrate --reset
```

Output is sth like
```shell
(base) chi@DESKTOP-AHUV8G6:~/chitruffle$ truffle migrate --reset

Compiling your contracts...
===========================
> Everything is up to date, there is nothing to compile.


Starting migrations...
======================
> Network name:    'development'
> Network id:      1004051250
> Block gas limit: 30000000 (0x1c9c380)


1_deploy_contracts.js
=====================

   Replacing 'ConvertLib'
   ----------------------
   > transaction hash:    0x07480d9388046b0d8b15a64005ca1ed40a505f56a008dd775b5a3f3995d6e596
   > Blocks: 0            Seconds: 120
   > contract address:    0x1Cd2B371630f0Eb875A35500b7E45dD6003c7980
   > block number:        5977
   > block timestamp:     1679424466
   > account:             0x4420429F87DC42023edDDA17566FAEe2d8e18976
   > balance:             11954
   > gas used:            157568 (0x26780)
   > gas price:           1 gwei
   > value sent:          0 ETH
   > total cost:          0.000157568 ETH


   Linking
   -------
   * Contract: MetaCoin <--> Library: ConvertLib (at address: 0x1Cd2B371630f0Eb875A35500b7E45dD6003c7980)

   Replacing 'MetaCoin'
   --------------------
   > transaction hash:    0xa81c9fb1244e22e7070687f43c32495108d3e4c90ff0ae1a8429a33de7d60e29
   > Blocks: 0            Seconds: 0
   > contract address:    0xbD7AF70d9662695D8DE9e079021D5e0B2F9Ef04b
   > block number:        5979
   > block timestamp:     1679424666
   > account:             0x4420429F87DC42023edDDA17566FAEe2d8e18976
   > balance:             11958
   > gas used:            416570 (0x65b3a)
   > gas price:           1 gwei
   > value sent:          0 ETH
   > total cost:          0.00041657 ETH

   > Saving artifacts
   -------------------------------------
   > Total cost:         0.000574138 ETH

Summary
=======
> Total deployments:   2
> Final cost:          0.000574138 ETH
```

# Interact with smart contracts (transaction, etc.)
Please follow: https://trufflesuite.com/docs/truffle/quickstart/#migrate-with-truffle-console

