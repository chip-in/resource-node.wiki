
***

## Classes

<dl>
<dt><a href="#ResourceNode">ResourceNode</a></dt>
<dd></dd>
<dt><a href="#ServiceEngine">ServiceEngine</a></dt>
<dd></dd>
<dt><a href="#Proxy">Proxy</a></dt>
<dd></dd>
<dt><a href="#Subscriber">Subscriber</a></dt>
<dd></dd>
<dt><a href="#Logger">Logger</a></dt>
<dd></dd>
</dl>

***

<a name="ResourceNode"></a>

## Class: ResourceNode
* [ResourceNode](#ResourceNode)
    * [new ResourceNode(coreNodeURL, nodeClassName)](#new_ResourceNode_new)
    * [.logger](#ResourceNode+logger) : <code>[Logger](#Logger)</code>
    * [.nodeClassName](#ResourceNode+nodeClassName) : <code>string</code>
    * [.started](#ResourceNode+started) : <code>boolean</code>
    * [.start()](#ResourceNode+start) ⇒ <code>Promise</code>
    * [.stop()](#ResourceNode+stop) ⇒ <code>Promise</code>
    * [.registerServiceClasses(classes)](#ResourceNode+registerServiceClasses)
    * [.searchServiceEngine(serviceClassName, [query])](#ResourceNode+searchServiceEngine) ⇒ <code>Array.&lt;[ServiceEngine](#ServiceEngine)&gt;</code>
    * [.fetch(path, [option])](#ResourceNode+fetch) ⇒ <code>Promise.&lt;Response&gt;</code>
    * [.mount(path, mode, proxy, option)](#ResourceNode+mount) ⇒ <code>Promise.&lt;string&gt;</code>
    * [.unmount(handle)](#ResourceNode+unmount) ⇒ <code>Promise</code>
    * [.subscribe(topicName, subscriber)](#ResourceNode+subscribe) ⇒ <code>Promise.&lt;string&gt;</code>
    * [.unsubscribe(key)](#ResourceNode+unsubscribe) ⇒ <code>Promise</code>
    * [.publish(topicName, message)](#ResourceNode+publish) ⇒ <code>Promise</code>
    * [.setBasicAuthorization(userId, password)](#ResourceNode+setBasicAuthorization)
    * [.setJWTAuthorization(jwt, updatePath)](#ResourceNode+setJWTAuthorization)
    * [.getContext()](#ResourceNode+getContext) ⇒ <code>object</code>
    * [.setCustomParameter(name, value)](#ResourceNode+setCustomParameter) ⇒ <code>Promise</code>
    * [.addEventListener(type, listener)](#ResourceNode+addEventListener) ⇒ <code>string</code>
    * [.removeEventListener(listenerId)](#ResourceNode+removeEventListener)

<a name="new_ResourceNode_new"></a>

### new ResourceNode(coreNodeURL, nodeClassName)
コンストラクタ


| Param | Type | Description |
| --- | --- | --- |
| coreNodeURL | <code>string</code> | コアノードURL |
| nodeClassName | <code>string</code> | ノードクラス |

<a name="ResourceNode+logger"></a>

### resourceNode.logger : <code>Logger</code>
ロガー

<a name="ResourceNode+nodeClassName"></a>

### resourceNode.nodeClassName : <code>string</code>
ノードクラス名

<a name="ResourceNode+started"></a>

### resourceNode.started : <code>boolean</code>
起動状態を表すフラグ

<a name="ResourceNode+start"></a>

### resourceNode.start() ⇒ <code>Promise</code>
リソースノードを起動する

**Returns**: <code>Promise</code> - 起動完了または失敗時に状態遷移するPromiseオブジェクト  

<a name="ResourceNode+stop"></a>

### resourceNode.stop() ⇒ <code>Promise</code>
リソースノードを停止する

**Returns**: <code>Promise</code> - 停止完了または失敗時に状態遷移するPromiseオブジェクト  

<a name="ResourceNode+registerServiceClasses"></a>

### resourceNode.registerServiceClasses(classes)
サービスクラスに対応する実装クラスを登録する


| Param | Type | Description |
| --- | --- | --- |
| classes | <code>object</code> | キーにサービスクラス、値にサービスクラス実装のクラスオブジェクト |

<a name="ResourceNode+searchServiceEngine"></a>

### resourceNode.searchServiceEngine(serviceClassName, [query]) ⇒ <code>Array.&lt;ServiceClass&gt;</code>
指定されたサービスクラス、オプションに該当するサービスクラス実装を取得する.

**Returns**: <code>Array.&lt;ServiceClass&gt;</code> - 条件に該当するサービスクラスインスタンスの配列.該当無しの場合要素数0の配列  

| Param | Type | Description |
| --- | --- | --- |
| serviceClassName | <code>string</code> | 検索対象サービスクラス名 |
| [query] | <code>object</code> | 検索条件とする構成情報.この引数が指定された場合、第一引数指定内容に該当するもののうち、本引数で指定された属性の値とサービスエンジンの構成情報とが一致するものが取得対象となる |

<a name="ResourceNode+fetch"></a>

### resourceNode.fetch(path, [option]) ⇒ <code>Promise.&lt;resp&gt;</code>
コアノードに対してHTTPリクエストを送信する

**Returns**: <code>Promise.&lt;Response&gt;</code> - HTTP応答受信後または失敗後に状態遷移するPromiseオブジェクト.  
**See**: https://developer.mozilla.org/ja/docs/Web/API/Fetch_API  

| Param | Type | Description |
| --- | --- | --- |
| path | <code>string</code> | リクエストパス |
| [option] | <code>object</code> | リクエストオプション |

<a name="ResourceNode+mount"></a>

### resourceNode.mount(path, mode, proxy, option) ⇒ <code>Promise.&lt;string&gt;</code>
指定したパスで逆接続プロキシを登録する

**Returns**: <code>Promise.&lt;string&gt;</code> - 登録後または失敗後に状態遷移するPromiseオブジェクト.成功時には マウントハンドルとして使用する文字列が返る.このハンドルは、unmount時に必要となる.  

| Param | Type | Description |
| --- | --- | --- |
| path | <code>string</code> | パス |
| mode | <code>string</code> | モード. "singletonMaster"(Master/Slave による冗長構成),  "loadBalancing"(複数のノードによる負荷分散), "localOnly"(ノード内専用のサービス) のいずれか |
| proxy | <code>[Proxy](#Proxy)</code> | Proxyオブジェクト |
| option | <code>object</code> | マウントオプション<dl><dt>remount</dt><dd>切断から再接続した後で自動でリマウントするフラグ（default: true）</dd><dt>onDisconnect</dt><dd>切断時コールバック</dd><dt>onReconnect</dt><dd>再接続時コールバック</dd><dt>onRemount</dt><dd>リマウント時コールバック</dd></dl> |


<a name="ResourceNode+unmount"></a>

### resourceNode.unmount(handle) ⇒ <code>Promise</code>
指定したパスの逆接続プロキシ登録を解除する

**Returns**: <code>Promise</code> - 登録解除後または失敗後に状態遷移するPromiseオブジェクト.  

| Param | Type | Description |
| --- | --- | --- |
| handle | <code>string</code> | マウントハンドル |

<a name="ResourceNode+subscribe"></a>

### resourceNode.subscribe(topicName, subscriber) ⇒ <code>Promise.&lt;string&gt;</code>
指定したトピックを購読する

**Returns**: <code>Promise.&lt;string&gt;</code> - 購読処理完了時、unsubscribeするためのキー文字列を返すPromiseオブジェクト.  
**See**: https://www.ibm.com/developerworks/jp/websphere/library/wmq/mqtt31_spec/  

| Param | Type | Description |
| --- | --- | --- |
| topicName | <code>string</code> | トピック名 |
| subscriber | <code>[Subscriber](#Subscriber)</code> | Subscriberオブジェクト |

<a name="ResourceNode+unsubscribe"></a>

### resourceNode.unsubscribe(key) ⇒ <code>Promise</code>
指定したトピックの購読を終了する

**Returns**: <code>Promise</code> - 購読終了処理完了時に状態遷移するPromiseオブジェクト  
**See**: https://www.ibm.com/developerworks/jp/websphere/library/wmq/mqtt31_spec/  

| Param | Type | Description |
| --- | --- | --- |
| key | <code>string</code> | 購読時に取得したキー文字列 |

<a name="ResourceNode+publish"></a>

### resourceNode.publish(topicName, message) ⇒ <code>Promise</code>
指定したトピックにメッセージを配信する

**Returns**: <code>Promise</code> - 処理完了時に状態遷移するPromiseオブジェクト  
**See**: https://www.ibm.com/developerworks/jp/websphere/library/wmq/mqtt31_spec/  

| Param | Type | Description |
| --- | --- | --- |
| topicName | <code>string</code> | トピック名 |
| message | <code>string</code> | メッセージ |

<a name="ResourceNode+setBasicAuthorization"></a>

### resourceNode.setBasicAuthorization(userId, password)
コアノード接続時のID/パスワード認証情報を設定する.


| Param | Type | Description |
| --- | --- | --- |
| userId | <code>string</code> | ユーザID |
| password | <code>string</code> | パスワード |

<a name="ResourceNode+setJWTAuthorization"></a>

### resourceNode.setJWTAuthorization(jwt, updatePath)
コアノード接続時のJWT認証情報を設定する.

| Param | Type | Description |
| --- | --- | --- |
| jwt| <code>string</code> | JWT |
| updatePath| <code>string</code> | トークン更新サービスのパス（default: "/core.JWTUpdate"） |

<a name="ResourceNode+getContext"></a>

### resourceNode.getContext() ⇒ <code>object</code>
ユーザや動作環境を保持するコンテキストオブジェクトを取得する.

**Returns**: <code>object</code> - コンテキストオブジェクト  
<a name="ResourceNode+setCustomParameter"></a>

### resourceNode.setCustomParameter(name, value) ⇒ <code>Promise</code>
コンテキストオブジェクトに個別設定情報を設定する.

**Returns**: <code>Promise</code> - 処理完了後に応答するPromiseオブジェクト  

| Param | Type | Description |
| --- | --- | --- |
| name | <code>string</code> | 個別設定のプロパティ名 |
| value | <code>\*</code> | プロパティ値 |

<a name="ResourceNode+addEventListener"></a>

### resourceNode.addEventListener(type, listener) ⇒ <code>string</code>
イベントリスナを登録する

**Returns**: <code>string</code> - リスナ解除時に指定するID  

| Param | Type | Description |
| --- | --- | --- |
| type | <code>string</code> | "disconnect"（コアノード接続断）または "connect"（コアノード接続）  |
| listener | <code>function</code> | listener 通知リスナ |

<a name="ResourceNode+removeEventListener"></a>

### resourceNode.removeEventListener(listenerId)
リスナを解除する

| Param | Type | Description |
| --- | --- | --- |
| listenerId | <code>string</code> | 登録時のID |



<a name="ServiceEngine"></a>

## Class: ServiceEngine

* [ServiceEngine](#ServiceEngine)
    * [new ServiceEngine([option])](#new_ServiceEngine_new)
    * *[.start(node)](#ServiceEngine+start) ⇒ <code>Promise</code>*
    * *[.stop(node)](#ServiceEngine+stop) ⇒ <code>Promise</code>*

<a name="new_ServiceEngine_new"></a>

### new ServiceEngine([option])
コンストラクタ


| Param | Type | Description |
| --- | --- | --- |
| [option] | <code>object</code> | コアノードに登録された構成情報 |

<a name="ServiceEngine+start"></a>

### *serviceEngine.start(node) ⇒ <code>Promise</code>*
サービスエンジンを起動する

**Returns**: <code>Promise</code> - 起動完了後に状態遷移するPromiseオブジェクト  

| Param | Type | Description |
| --- | --- | --- |
| node | [<code>ResourceNode</code>](#ResourceNode) | リソースノード |

<a name="ServiceEngine+stop"></a>

### *serviceEngine.stop(node) ⇒ <code>Promise</code>*
サービスエンジンを終了する

**Returns**: <code>Promise</code> - 終了後に状態遷移するPromiseオブジェクト  

| Param | Type | Description |
| --- | --- | --- |
| node | [<code>ResourceNode</code>](#ResourceNode) | リソースノード |



<a name="Proxy"></a>

## Class: Proxy

* [Proxy](#Proxy)
    * [new Proxy()](#new_Proxy_new)
    * *[.onReceive(req, res)](#Proxy+onReceive) ⇒ <code>Promise.&lt;http.ServerResponse&gt;</code>*

<a name="new_Proxy_new"></a>

### new Proxy()
逆接続プロキシのリクエスト受信後のコールバック処理クラスのインタフェース

<a name="Proxy+onReceive"></a>

### *proxy.onReceive(req, res) ⇒ <code>Promise.&lt;http.ServerResponse&gt;</code>*
リクエスト受信時に呼び出されるコールバック関数

**Returns**: <code>Promise.&lt;http.ServerResponse&gt;</code> - 処理完了後、responseを返すPromiseオブジェクト  
**See**: https://nodejs.org/dist/latest-v8.x/docs/api/http.html  

| Param | Type | Description |
| --- | --- | --- |
| req | <code>http.IncomingMessage</code> | HTTPリクエスト |
| res | <code>http.ServerResponse</code> | HTTPレスポンス |


<a name="Subscriber"></a>

## Class: Subscriber

* [Subscriber](#Subscriber)
    * [new Subscriber()](#new_Subscriber_new)
    * *[.onReceive(msg)](#Subscriber+onReceive)*

<a name="new_Subscriber_new"></a>

### new Subscriber()
コンストラクタ

<a name="Subscriber+onReceive"></a>

### *subscriber.onReceive(msg)*
メッセージ受信後のコールバック関数


| Param | Type | Description |
| --- | --- | --- |
| msg | <code>Buffer</code> | メッセージ |



<a name="Logger"></a>

## Class: Logger

* [Logger](#Logger)
    * [.debug(msg, substN)](#Logger+debug)
    * [.info(msg, substN)](#Logger+info)
    * [.warn(msg, substN)](#Logger+warn)
    * [.error(msg, substN)](#Logger+error)

<a name="Logger+debug"></a>

### logger.debug(msg, substN)
デバッグレベルログを出力する


| Param | Description |
| --- | --- |
| msg | 0 個以上の置換文字列 (substitution strings)を含む JavaScript 文字列 |
| substN | JavaScript オブジェクトと msg 内の置換文字列を置換.これにより、出力の書式の詳細な制御が可能となります.可変長で、N個のパラメータを指定できる. |

<a name="Logger+info"></a>

### logger.info(msg, substN)
情報レベルログを出力する


| Param | Description |
| --- | --- |
| msg | 0 個以上の置換文字列 (substitution strings)を含む JavaScript 文字列 |
| substN | JavaScript オブジェクトと msg 内の置換文字列を置換.これにより、出力の書式の詳細な制御が可能となります.可変長で、N個のパラメータを指定できる. |

<a name="Logger+warn"></a>

### logger.warn(msg, substN)
警告レベルログを出力する


| Param | Description |
| --- | --- |
| msg | 0 個以上の置換文字列 (substitution strings)を含む JavaScript 文字列 |
| substN | JavaScript オブジェクトと msg 内の置換文字列を置換.これにより、出力の書式の詳細な制御が可能となります.可変長で、N個のパラメータを指定できる. |

<a name="Logger+error"></a>

### logger.error(msg, substN)
エラーレベルログを出力する


| Param | Description |
| --- | --- |
| msg | 0 個以上の置換文字列 (substitution strings)を含む JavaScript 文字列 |
| substN | JavaScript オブジェクトと msg 内の置換文字列を置換.これにより、出力の書式の詳細な制御が可能となります.可変長で、N個のパラメータを指定できる. |

