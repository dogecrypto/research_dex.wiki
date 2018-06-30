## 概要

* 要約
  * ![Pivx](https://github.com/BlocknetDX/BlockDX)ベースのノード利用
  * 人気はあまりない
  * 11レポジトリ
  * 2014年から開発
  * Centralized Exchange


* link 
  * https://www.blocknet.co/
  * https://api.blocknet.co/
  * https://github.com/BlocknetDX/blocknet-docs/blob/master/blocknetDXtrader-setup.md
  * Tutorial: https://github.com/BlocknetDX/blocknet-docs/blob/master/blocknetDXtrader-setup.md
  * https://steemit.com/@theblocknet
  * https://medium.com/@theblocknetchannel
  * https://www.reddit.com/r/theblocknet/

## ライブラリ

* https://github.com/BlocknetDX/BlockDX
  * node

* https://github.com/BlocknetDX/blockdx-ui
  * UI  
  * Ansible製

* https://github.com/BlocknetDX/dockerimages
  * docker
  * https://hub.docker.com/u/blocknetdx/

## ドキュメント

### ノードの動かし方

* docker使うとよい

```
docker run -d --name=snode -p 41412:41412 blocknetdx/servicenode:3.9.22
```

### GUI

This project was generated with [Angular CLI](https://github.com/angular/angular-cli) version 1.4.1.

Start the dev server:
`npm start`

Navigate to `http://localhost:4200/`. The app will automatically reload if you change any of the source files.

To run with the Mock (in-memory) API, run `npm start -- -e="mock"`.


`npm run start-app`


* https://github.com/BlocknetDX/blockdx-ui