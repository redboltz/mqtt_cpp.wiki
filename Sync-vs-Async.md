# Three clients
mqtt_cpp has three clients.

## sync_client
sync_client can use synchronous interface. The synchronous interfaces are **not** explicitly named. For example, publish() is a synchronous interface.
Synchronous interface uses underlying synchronous interface e.g. Boost.Asio `write()`. Synchronous interface function returns when the data is written into the socket. So you can destroy the data you passed to the interface after the function is returned.
[[automatically sending messages]] are send synchronously.

## async_client
async_client can use asynchronous interface. The asynchronous interfaces are explicitly named. For example, async_publish() is a asynchronous interface.
## client