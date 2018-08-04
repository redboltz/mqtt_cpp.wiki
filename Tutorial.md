# First step to create mqtt client

Include the header file for client.

```cpp
#include <mqtt_client_cpp.hpp>
```

Define io_context.

```cpp
int main() {
    boost::asio::io_context ioc;
```

Create client.

```cpp
    auto c = mqtt::make_client(ioc, "localhost", 1883);
```

Do client settings.

```cpp
    c->set_client_id("cid1");
    c->set_clean_session(true);
```

Set handlers.

```cpp
    c->set_connack_handler(
        [](bool sp, std::uint8_t connack_return_code) {
            return true;
        }
    );
    c->set_close_handler(
        [] {
        }
    );
    c->set_error_handler(
        []
        (boost::system::error_code const& ec) {
        }
    );
    c->set_puback_handler(
        [](std::uint16_t packet_id) {
            return true;
        }
    );
    c->set_pubrec_handler(
        [](std::uint16_t packet_id) {
            return true;
        }
    );
    c->set_pubcomp_handler(
        [](std::uint16_t packet_id) {
            return true;
        }
    );
    c->set_suback_handler(
        [](std::uint16_t packet_id, std::vector<boost::optional<std::uint8_t>> results) {
            return true;
        }
    );
    c->set_publish_handler(
        []
        (std::uint8_t header,
         boost::optional<std::uint16_t> packet_id,
         std::string topic_name,
         std::string contents) {
            return true;
        }
    );
```

Register connect command.

```cpp
    c->connect();
```

Run io_context.

```cpp
    ioc.run();
}
```

Actual connection is executed from `ioc.run()`.

Compile it.

```
clang++ -std=c++14 -D MQTT_NO_TLS -I path_to_mqtt_cpp tutorial.cpp -lboost_system -lpthread
```

This tutorial doesn't use TLS, so defines `MQTT_NO_TLS`.

