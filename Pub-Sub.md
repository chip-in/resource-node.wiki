# Pub/Sub
リソースノードは、MQTT(over WebSocket) によるPub/Sub 機能を提供する。

## MQTT仕様
リソースノードのMQTT処理の仕様を以下に示す。

- QOS1 で配信される・・・pub/sub を実装するアプリはメッセージを重複排除しなければならない
- Retain 有効で配信される
