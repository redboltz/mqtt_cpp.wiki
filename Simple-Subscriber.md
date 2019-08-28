# Simple Subscriber

This program subscribes the topic `mqtt_cpp_topic1` QoS2 (exactly once). And if publish is received, then print the contents.

There is no new things, but it is useful to test other tutorial program.

```cpp
#include <iostream>
#include <mqtt_client_cpp.hpp>

int main() {
    boost::asio::io_context ioc;
    auto c = mqtt::make_sync_client(ioc, "test.mosquitto.org", 1883);

    c->set_client_id("cid2");
    c->set_clean_session(true);
    c->set_keep_alive_sec(30);

    c->set_connack_handler(
        [&c](bool sp, std::uint8_t connack_return_code) {
            std::cout << "Connack handler called" << std::endl;
            std::cout << "Session Present: " << std::boolalpha << sp << std::endl;
            std::cout << "Connack Return Code: "
                      << mqtt::connect_return_code_to_str(connack_return_code) << std::endl;
            if (connack_return_code == mqtt::connect_return_code::accepted) {
                c->subscribe("mqtt_cpp_topic1", mqtt::qos::exactly_once);
            }
            return true;
        }
    );
    c->set_close_handler(
        [] {
            std::cout << "closed" << std::endl;
        }
    );
    c->set_suback_handler(
        [&c](std::uint16_t packet_id, std::vector<boost::optional<std::uint8_t>> results) {
            std::cout << "suback received. packet_id: " << packet_id << std::endl;
            for (auto const& e : results) {
                if (e) {
                    std::cout << "subscribe success: " << mqtt::qos::to_str(*e) << std::endl;
                }
                else {
                    std::cout << "subscribe failed" << std::endl;
                }
            }
            c->publish("topic1", "test1", mqtt::qos::at_most_once);
            return true;
        }
    );
    c->set_publish_handler(
        [&c]
        (std::uint8_t header,
         boost::optional<std::uint16_t> packet_id,
         std::string topic_name,
         std::string contents) {
            std::cout << "publish received. "
                      << "dup: " << std::boolalpha << mqtt::publish::is_dup(header)
                      << " pos: " << mqtt::qos::to_str(mqtt::publish::get_qos(header))
                      << " retain: " << mqtt::publish::is_retain(header) << std::endl;
            if (packet_id)
                std::cout << "packet_id: " << *packet_id << std::endl;
            std::cout << "topic_name: " << topic_name << std::endl;
            std::cout << "contents: " << contents << std::endl;
            return true;
        }
    );

    c->publish("mqtt_cpp_topic1", "test1", mqtt::qos::at_least_once);

    c->connect();

    ioc.run();
}
```

`test.mosquitto.org` seems to disconnect if the client doesn't send keep alive packet, so `set_keep_alive_sec()` is called.