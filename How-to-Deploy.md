CKB Oracle Bridge includes two parts: server(Node.js) and client(Vue.js).

### Server

The server part needs time to indexer with [ckb-lumos](https://github.com/nervosnetwork/lumos) and should be deployed first.

1. Run ckb node([Testnet](https://docs.nervos.org/docs/basics/guides/testnet) and [Mainnet](https://docs.nervos.org/docs/basics/guides/mainnet)) whose [WebSocket](https://github.com/nervosnetwork/ckb/wiki/RPC-subscription) config is enabled
2. Clone the repository and install dependencies
```
$ git clone https://github.com/duanyytop/ckb-oracle-bridge
$ cd ckb-oracle-bridge
$ yarn bootstrap
```
3. Update `ckb-node-url` and `ckb-websoket-url` for `.env` file which can be copied from `server/.env.example`
4. `yarn start:server` command will make the development environment work well
5. [PM2](https://pm2.keymetrics.io/docs/usage/quick-start/) can make the production environment work well
```
// For example
pm2 start --name ckb-oracle-bridge-server 'yarn start:server'
```
6. The server needs time to indexer ckb blockchain data and `indexer tip number: 0x5f47a --- ckb node tip number: 0x5f47a`(`ckb-node` and `ckb-indexer` sync completely) will be displayed.

### Client

1. Update `VUE_APP_SERVER_URL` with the above server URL for `.env` file which can be copied from `client/.env.example`
1. Running `yarn start:client` will make the development environment work well
2. Running `yarn build:client` will compile and minify for production in `dist` directory
3. [Nginx](https://www.nginx.com/) or [PM2](https://pm2.keymetrics.io/docs/usage/quick-start/) and [serve](https://github.com/zeit/serve) can make the production environment work well
```
$ pm2 start --name ckb-oracle-bridge-client 'serve -s dist -l 4000'
```