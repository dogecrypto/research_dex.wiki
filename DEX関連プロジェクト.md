## 調査方法

Etherscanのdex、Etherscanのtoken, Coinmarketcapのtokenあたりから調査していく
dappradar利用するのもあり

* link
  * https://coinmarketcap.com/tokens/
  * https://etherscan.io/tokens
  * https://etherscan.io/dextracker
  * https://etherscan.io/stat/dextracker
  * https://dappradar.com/
  * https://github.com/distribuyed/index
    * dexの完全なるまとめ
  * https://github.com/evbots/dex-protocols
    * プロトコルまとめ
  * https://github.com/Overtorment/awesome-smart-contracts
  * https://github.com/john-light/decentralized-marketplaces

### 統計データ

4位のDDEX以外は1%未満

```
1	Ether Delta	3129644	59.7319%
2	IDEX	1724353	32.9107%
3	Bancor Network	167656	3.1999%
4	DDEX	127994	2.4429%
5	Radar Relay	38455	0.7339%
6	Kyber Network	29635	0.5656%
7	Airswap	12628	0.2410%
8	Enclaves	6475	0.1236%
9	TokenJar	668	0.0127%
10	Paradex	638	0.0122%
11	Shark Relay	619	0.0118%
12	Tokenlon	486	0.0093%
13	Erc dEX	178	0.0034%
14	IDT Exchange	58	0.0011%
```
上位のetherdelta(forkdelta)、idex、bancor、radar relay、airswap、0xあたり参考にするのが良さそう。

あまり使われていないが0x使ってるいい感じのUIとか実装してるプロジェクト参考にするのもあり。

* https://etherscan.io/stat/dextracker


## DEX関連プロジェクト(Ethereumオンリー)

* idex
  * 現状一番人気のプロジェクト
  * auroraDAO
  * smart contract、API
  * あまり解説はない(Readmeとか)
  * https://idex.market/
  * https://github.com/AuroraDAO
  * https://github.com/AuroraDAO/idex-api-docs

* forkdelta
  * etherdeltaのフォーク版
  * 小規模プロジェクトなのが利点、ソース量が少ないので理解しやすい
  * https://github.com/forkdelta/
  * https://forkdelta.github.io/

* ethfinex
  * https://www.ethfinex.com/
  * https://github.com/ethfinex

* 0x
  * token rank 10
  * relay (offchain orderをサーバーに保存して、取引成立したらブロックチェーンに書き込む方式？) とか実装
  * 0xを利用してるプロジェクト(主にdex)はそこそこある
  * dex作る場合にはかなり参考になるはずのプロジェクト
  * https://0xproject.com/
  * https://github.com/0xProject

* bancor
  * token rank 25
  * 取引価格は自動計算
  * 取引所ではない
  * 販売所に近い？
  * https://www.bancor.network/
  * https://about.bancor.network/
  * https://github.com/bancorprotocol

* kyber
  * token rank 32
  * KyberNetwork is a new system which allows the exchange and conversion of digital assets.
  * オープンソース多数公開
  * web wallet、smart contract、airdropツールなどなど
  * web walletはなかなかよさげ？
  * ropstenとかにもdeployしている
  * https://kyber.network/
  * https://ropsten.kyber.network/exchange
  * https://github.com/kybernetwork
  * https://github.com/KyberNetwork/smart-contracts
  * https://github.com/KyberNetwork/KyberWallet


* airswap
  * token rank 151
  * オフチェーン注文
  * https://etherscan.io/token/0x27054b13b1b798b345b591a4d22e6562d47ea75a#readContract
  * https://www.airswap.io/
  * https://github.com/airswap

* district0x
  * token rank 153
  * oasis dexとかとも関連あり
  * clojure大好き
  * https://district0x.io/
  * https://github.com/district0x

* openledger
  * graphene-ui、bitshare ui使っている
  * bitshare利用？
  * https://openledger.info/
  * https://github.com/openledger

* bisq
  * https://bisq.network/
  * オープンソースアプリが優秀？

* ddex
  * dex
  * オープンソースプロジェクトは少なめ
  * https://ddex.io/
  * https://github.com/ddexnet

* radar relay
  * 0x利用
  * SDK, bot, APIなど
  * relay実装はなし、UIも
  * https://radarrelay.com/
  * https://github.com/RadarRelay


* erc dex
  * https://ercdex.com/

* token jar
  * https://tokenjar.io/
  * https://support.tokenjar.io/

* oasis dex
  * https://oasisdex.com/
  * https://github.com/OasisDEX
  * https://github.com/OasisDEX/oasis/wiki

* open relay
  * https://openrelay.xyz/

* paradex
  * https://paradex.io/

* decent.exchange
  * https://decent.exchange/

## DEX関連プロジェクト(Ethereum以外も含む)

* bitshare
  * coin rank 32
  * grapheneベース
  * メジャー通貨のatomic swap可能
  * win, mac, linuxアプリあり
  * かなり前からある取引所
  * Daniel Larimer関連プロジェクト
  * このUI使ってるところが多い
  * https://bitshares.org
  * https://github.com/bitshares
  * https://coinmarketcap.com/currencies/bitshares/

* waves
  * coin rank 42
  * オープンソースがかなり充実してるプロジェクト
  * bitshareより活発な印象
  * 取引所作る際には一番参考になりそう
  * waves platform上には15892 tokenがある
  * Scala、TypeScript利用
  * blockchainは独自実装？
  * https://docs.wavesplatform.com/
  * https://wavesplatform.com/
  * https://wavesplatform.com/developers
  * https://github.com/wavesplatform
  * https://github.com/wavesplatform/Waves
  * http://dev.pywaves.org/generators/
  * https://coinmarketcap.com/currencies/waves/


* loopring
  * rank 58
  * 0xに近い？
  * チャイナ
  * https://loopring.org/
  * The protocol for decentralized token exchange.

* komodo
  * rank 61
  * dex related project?
  * Zcashからフォークされたコインで匿名性が高く、世界で初めてアトミックスワップの実装に取り組んだ仮想通貨です。
  * オープンソースが充実している
  * https://komodoplatform.com/
  * https://github.com/KomodoPlatform

* blocknet
  * coin rank 114
  * https://www.blocknet.co/
  * https://coinmarketcap.com/currencies/blocknet/

* shapeshift
  * https://shapeshift.io
  * MyCryptoとかで使われてる　

* airswap
  * token rank 151
  * オフチェーン注文
  * https://etherscan.io/token/0x27054b13b1b798b345b591a4d22e6562d47ea75a#readContract
  * https://www.airswap.io/
  * https://github.com/airswap

* district0x
  * token rank 153
  * oasis dexとかとも関連あり
  * clojure大好き
  * https://district0x.io/
  * https://github.com/district0x

* https://github.com/decred
  * https://github.com/decred/atomicswap
  * https://github.com/AltCoinExchange/ethatomicswap
    * 開発してる？

* https://github.com/BANKEX
  
* https://komodoplatform.com/barterdex-added-to-blockfolio/

* https://swap.online/
  * https://github.com/swaponline/
  * まだできたばかりかな

* https://github.com/DeltaBalances/DeltaBalances.github.io
  * forkdeltaに近い？
  * reactとかは使っていない
  * 結構参考になるね
  * forkdeltaというかdexまとめ管理？
  * The Ethereum decentralized exchange assistant. Check token balances, transaction details & trade history. 

* https://github.com/0xchange/0xchange
  * 0xの利用例

* https://github.com/lunochkin/dex
  * 0x based dex

* https://github.com/OasisDEX/oasis-react
  * oasis frontend
  * dexもswapもあるのか
  * react
  * https://github.com/OasisDEX
  * https://github.com/OasisDEX/oasis-direct
  * https://github.com/OasisDEX/oasis
  * テストネットワークの有名コイン情報とかわかってよい

* https://github.com/ProofSuite/amp-dex
  * 見てないけど動くかも
  * https://www.proofsuite.com/
  * https://github.com/ProofSuite/amp-exchange-components
  * チャートライブラリも


* https://github.com/protinam/0x-orderbook-server
  * orderbook server
  * apiの実装例

## UI関連

* https://github.com/openledger/graphene-ui
* https://github.com/cryptonomex/graphene-ui