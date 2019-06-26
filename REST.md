# REST
リソースノードは、RESTサーバおよびRESTクライアントの機能を提供する。
## REST サーバ
mount 関数を使用することで、コアノードの指定したパスへのリクエストを受信することができる。また、unmount 関数によってRESTサービスを停止することができる。
### パスの制限
対象となるパスは、"/a/アプリケーション名/" の形式でなければならない。
### モード
マウント実行時の動作モードを以下に示す。

| モード| 説明 |
----|---- 
| singletonMaster | Master/Slave による冗長構成。他のリソースノードが指定パスをマウントしている場合、マウント処理はブロックされる |
| loadBalancing | 複数のノードによる負荷分散 |
| localOnly | ノード内専用のサービス。このモードでマウントされたパスは、このリソースノードの fetch 経由でのみアクセス可能となり、コアノード経由ではアクセスされない |

### コード例
```JavaScript
class ProxyImpl extends Proxy{
  constructor(rnode) {
    super();
    this.rnode = rnode;
  }
  onReceive(req, res) {
    res.writeHead(200);
    res.end("requestURL is =>" + req.url)
    return Promise.resolve(res)
  }
}
class MyProxyService extends ServiceEngine{
  constructor(option){
    this.path = option.path;
    this.proxy = new ProxyImpl()
  }
  start(rnode){
    return rnode.mount("/a/my-proxy-service/", "loadBalancing", this.proxy)
    .then((mountId)=>this.mountId = mountId)
    .then(()=>rnode.fetch("/a/my-proxy-service/path_is_prefix_match")
    .then((resp)=>resp.text())
    .then((txt)=>console.log(txt)) // "requestURL is => http://core_node_fqdn/a/my-proxy-service/path_is_prefix_match"
  }
  stop(rnode) {
    return rnode.unmount(this.mountId);
  }
}
```
## REST クライアント
fetch 関数を使用することで、REST およびその他のHTTPクライアント動作を実現できる。
### Fetch APIとの差異
リソースノードが提供するfetch 関数について、Fetch API(https://fetch.spec.whatwg.org/) との差異を以下に示す。
- 参照先が、自リソースノードによってlocalOnly モードでマウントされたパスに該当する場合、HTTPリクエストを送信せず、mount 関数でバインドされたProxy インスタンス処理を実行する。