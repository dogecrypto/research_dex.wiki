## 概要

![Pivx](https://github.com/BlocknetDX/BlockDX)ベースのノード利用

11レポジトリ

* https://www.blocknet.co/
* https://api.blocknet.co/
* https://github.com/BlocknetDX/blocknet-docs/blob/master/blocknetDXtrader-setup.md

## ライブラリ

* https://github.com/BlocknetDX/BlockDX
  * node

* https://github.com/BlocknetDX/blockdx-ui
  * UI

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