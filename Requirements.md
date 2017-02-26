## Compiler

mqtt_client_cpp requires C++14 compiler. The only feature that mqtt_client_cpp requires C++14 is binary literals. e.g.) 0b00001111
Some C++11 compiler might support the binary literals.

## Boost Libraries
mqtt_client_cpp requires the Boost Libraries 1.57.0 or later (See #33).

If you want to execute tests of mqtt_client_cpp, it requires the Boost Libraries 1.59.0 or later.

## OpenSSL
If you want to use TLS features, OpenSSL 1.0.2* is required. See [[Config#mqtt_no_tls]]

## Beast
If you want to use WebSocket, Beast is required. See [[Config#mqtt_use_ws]]