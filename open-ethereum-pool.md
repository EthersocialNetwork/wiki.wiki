## Open-Ethereum-pool setup for EtherSocial Network

EtherSoical Network uses the modified source code based on the original [open-ethereum-pool](https://github.com/sammy007/open-ethereum-pool)

### setup pool backend
1. download source code from ESN github.
~~~
$ git clone https://github.com/EthersocialNetwork/open-ethereum-pool
~~~
ℹ️ ESN has two Github repos. One is the original source code repo. at https://github.com/ethersocial The other is community driven work repo. at https://github.com/EthersocialNetwork. The purpose of the community-driven working repo. is to contribute to the whole Ethereum ecosystem.

2. setup [[golang]]

3. compile [[open-ethreum-pool]]
~~~.sh
# check golang version
$ which go
/usr/bin/go
$ go version
go version go1.10.4 linux/amd64
# compile
$ make all
~~~
4. setup pool `config.json` files.
   

### setup Frontend web page
1. setup [[node]] and npm
2. `npm install`
3. `bower install`
If your system does not have bower installed, try the following command
~~~
$ npm i bower
$ node_modules/.bin/bower install
~~~
4. `sh build.sh` or `node_modules/.bin/ember build` (you can ignore all build `error` messages)

5. setup `www/config/environment.js`
example)
```
PoolName: 'Ethersocial',
PoolTitle: 'Open EtherSocial Pool',
ApiUrl: '//pool.ethersocial.network/',
StratumHost: 'pool.ethersocial.network',
...
Unit: 'ESN',
EtherUnit: 'ESN',
...
BlockExplorerLink: 'https://ethersocial.net',
BlockExplorerAddrLink: 'https://ethersocial.net/addr',
...
BlockTime: 13.5, // calculated by backend on the fly
...
priceApiUrl: 'https://api.coinmarketcap.com/v1/ticker/ethersocial/?convert=KRW',
```
6. [[nginx]] web frontend
```
# cp /etc/nginx/sites-enabled/default /etc/nginx/sites-enabled/pool
# vi /etc/nginx/sites-enabled/pool
```

`/etc/nginx/sites-enabled/pool`
```

upstream api {
    server 127.0.0.1:8080;
}

...
    root /home/ethersocial/open-ethersocial-pool/www/dist; # where compiled web frontend file saved.
...
    location /api {
            proxy_pass http://api;
    }
...
```

7. or you can run `ember server` command to for the testing purpose.
   and connect to `http://localhost:4200`.

8. or you can setup [[nginx]] proxy, to connect `http://pool.foobar.net/` to proxy `http://localhost:4200`

