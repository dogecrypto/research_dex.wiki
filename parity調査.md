## 概要


Parity's goal is to be the fastest, lightest, and most secure Ethereum client. We are developing Parity using the sophisticated and cutting-edge Rust programming language. Parity is licensed under the GPLv3, and can be used for all your Ethereum needs.

From Parity Ethereum client version 1.10.0, the User Interface (UI) is accessible in a separate application called Parity UI. To keep using the UI in the browser (deprecated), [follow these steps](https://wiki.parity.io/FAQ-Basic-Operations,-Configuration,-and-Synchronization#the-parity-ui-application-isnt-working-the-way-i-want).

By default, Parity will also run a JSONRPC server on `127.0.0.1:8545` and a websockets server on `127.0.0.1:8546`. This is fully configurable and supports a number of APIs.


----

* https://github.com/paritytech/parity
* https://wiki.parity.io
  * Reactを使ったdappの使い方に関する説明などもしている
* https://github.com/kovan-testnet
  * kovanはparity利用

## 使い方

### kovanで使う例

```
parity --chain=kovan
```

* https://github.com/kovan-testnet/config
* https://github.com/cubedro/eth-net-intelligence-api