# MQTT v5
mqtt_cpp supports MQTT v5 since version 4.0.0.

## Client

When you create a client, pass the protocol_version argument.
If you want to use MQTT v5, then you create the client as follows:

```cpp
    auto c = mqtt::make_sync_client(ios, "localhost", port, mqtt::protocol_version::v5);
```

The default protocol_version is v3_1_1. So the following two code is the same meaning:

```cpp
    auto c = mqtt::make_sync_client(ios, "localhost", port, mqtt::protocol_version::v3_1_1);
```

```cpp
    auto c = mqtt::make_sync_client(ios, "localhost", port);
```

## Server
When you create a server, the server accepts all versions of MQTT protocol that mqtt_cpp supported. They are v3.1.1 and v5 currently.

```cpp
    auto s = mqtt::server<>(
        boost::asio::ip::tcp::endpoint(
            boost::asio::ip::tcp::v4(),
            boost::lexical_cast<std::uint16_t>(argv[1])
        ),
        ios
    );
```

If you want to limit accepting connection, then call `set_protocol_version()` with the accepting version.

```cpp
    s.set_protocol_version(mqtt::protocol_version::v5);
```

## Sending message

When you send a message e.g.) connect(), publish(), subscribe(), etc..., you can call the same name function both MQTT v5 and MQTT v3.1.1. 
Some of functions have additional parameter and additional overloads. You can send newly introduced `reason_code` and `property` on MQTT v5.


