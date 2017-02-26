#Configuration Macros

## MQTT_NO_TLS
If you define MQTT_NO_TLS macro, mqtt_client_cpp disables TLS features. So you don't need to prepare [OpenSSL](https://www.openssl.org/).

## MQTT_USE_WS
If you define MQTT_USE_WS macro, mqtt_client_cpp supports WebSocket using [Beast](https://github.com/vinniefalco/Beast).